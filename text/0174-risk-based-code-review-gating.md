- Start Date: 2026-12-14
- RFC Type: decision
- RFC PR: <link> <!-- TODO: fill in once the PR is opened; the PR number becomes this file's number -->
- RFC Status: draft

# Summary

We're proposing to adopt **risk-based code review gating** across our production
repositories, built on **Heimdall** — a GitHub App that rates every pull request
low or high risk against one company-wide rule set and gates merging on it. A
high-risk PR needs a human approval; a low-risk one doesn't.

The point is to stop treating every PR the same. Instead of "every change needs
a second human," we spend human review where the business impact actually is, so
teams keep their velocity and we still have a real, auditable change-management
control for SOC 2 and ISO 27001.

Heimdall already exists and is running in **advisory (shadow) mode** on
`getsentry/sentry` and `getsentry/getsentry`. What we're asking for here is the
decision to (1) roll it out to all production repos and (2) flip it from advisory
to **enforcing** once it clears a few readiness bars — accuracy, cost, coverage,
and a clean boundary with Warden.

# Motivation

There are two things pulling against each other, and this RFC is how we reconcile
them.

**1. We want engineers to keep moving.** The whole reason we can execute the way
we do is that we haven't dropped blanket friction on the teams doing the work.
Putting "a human must review every PR" back on every repo is exactly the kind of
thing we're trying to get away from. The goal is to give people more agency
safely, not to slow everything down until we've figured it out.

**2. We have to pass audit.** Our change-management controls are in scope for
SOC 2 Type 2 and ISO 27001. Right now a PR can be self-approved and merged with
no second human — that's the gap, and it's the thing most likely to turn into an
audit exception. New areas (Seer, Cloudflare, possibly MCP) are coming into
scope too. An exception isn't the end of the world, but it's friction we'd have
to explain to customers, and we'd rather not.

The hard part nobody had a clean answer for is **variable code review**:
deciding automatically *when* a change needs a human and when it doesn't, instead
of always-or-never. That's exactly what Heimdall does. And it's what lets us
answer the auditor's real question — "if no human reviewed this, what automated
control covered it, and is that enough?"

What we want out of this: most PRs (low risk) merge without a mandatory second
human, the high-impact ones reliably get caught and sent to a person, and every
decision is logged with reasoning so we can actually show the control works.

# Background

## Where compliance stands

- **SOC 2 Type 2 period:** Sep 1, 2026 – Aug 31, 2027.
- **ISO 27001 internal cycle:** May 1, 2026 – Apr 30, 2027; external audit
  ~July 2027.
- We can revise a control mid-period, but it has to be properly designed,
  implemented, validated, and backed by **~3 months of operating evidence**
  before it counts.
- Existing controls stay on in-scope repos until the replacement is fully live,
  so we don't open a gap.
- The guidance is: pilot first, validate, then cut over.

## What the auditors actually need the design to answer

Compliance boiled the requirements down to a handful of questions. Here's how
Heimdall answers each one:

| What they need | How Heimdall does it |
|---|---|
| Clear rules for what's high risk (infra architecture, critical-resource migrations, security-affecting config, etc.) → route to a human | `rules.toml` in the worker — one rule list for every repo |
| High-risk **always** gets a human; enforced, not skippable | Heimdall writes a merge-gating check; high risk requires human approval. The "can't skip it" part is finished by GitHub branch protection (a dependency) |
| Low-risk may be auto-approved **only if** it's validated with safeguards | Low risk passes the check; shadow mode + offline replay validate the classifier before we trust it |
| How is "low risk" decided — rules, AI, or both? | **Both** — a fixed company-wide rule set plus an LLM that reads the diff for intent |
| If AI rates risk, how do we show it's accurate? | Offline replay scored against human labels, a shadow classifier, and a dashboard sample of low-risk PRs for spot-checks |
| Every automated approval logged with reasoning, auditor-visible | Append-only audit log archived to a bucket, plus a reasoning comment on the PR |

## The principles behind the design

Taking a step back, a few principles drove the design:

- **One company-wide rule set, never per-repo.** What's risky doesn't really
  change from repo to repo. The moment you let people tune it per repo, someone
  says "well, in *my* service everything is high risk, so I review everything" —
  and we're right back where we started. The one thing that *is* genuinely
  per-repo — "this system needs this team to sign off" — is already handled by
  CODEOWNERS, so Heimdall complements that rather than replacing it.
- **Rules describe intent, not file paths.** The rule is "this changes how auth
  works," not "this touches `auth.ts`." The model reads the diff to figure out
  intent — it doesn't need the path-based version, and we're skeptical we ever do.
- **This is a sign-off gate, not a bug/vuln catcher.** We already have code
  review, security review, and Warden for integrity. Heimdall isn't trying to
  find bugs or vulnerabilities — it's trying to catch the changes with bigger
  impact or a business decision behind them that should have another human look.
  The kinds of things in scope: ingesting new data for a feature, changing
  permission/access scope in the product, changing customer comms like email
  contents.
- **Fail closed.** If it's not sure, it treats the PR as high risk.

## How it works

```
GitHub ──webhook──> heimdall (public)      verifies signature, queues a job
                        │
                        ▼
                  heimdall-jobs (Pub/Sub)  durable queue; no verdict is lost
                        │
                        ▼
                  heimdall-worker (private) reads the PR, runs the classifier,
                                            writes the gating check + comment,
                                            emits an audit record
```

The risk rating sits behind a single `RiskClassifier` interface — today that's
one LLM prompt over the rules and the diff. Swapping the model, or later
replacing it with a trained classifier, is a contained change; the approval
rules, the check, the comment, and the audit log all stay the same. There's also
an offline `replay` tool that re-rates historical PRs under a proposed model or
ruleset without touching GitHub or the audit log — that's how we evaluate changes
before shipping them.

# Supporting Data

We benchmarked the classifier by replaying the **500 most recently rated PRs**
from `getsentry/sentry` and `getsentry/getsentry` (Dec 9–12, 2026), each at the
commit the gate last rated, through the current `rules.toml` on **eight models**.
Full report: [Heimdall model benchmark](https://claude.ai/artifact/FoUuRDdzrH6qN5bEcFhUDT).

What we take from it so far:

- **Review load is in a reasonable place.** On the deployed model (Sonnet 5.5)
  with current rules, **46%** of PRs rate high (production under older rules was
  32%). Across the eight models the high share ranges 24–66%, which tells us the
  *rules* drive the load as much as the model does — so it's tunable, not stuck.
- **Cost and latency are fine.** Sonnet is **~$0.034/PR** at a **~6.5s** median;
  at ~400 ratings/day that's **~$410/month**. A cheap-first-pass setup (Haiku →
  Sonnet) roughly halves cost but adds misses, so it's a real tradeoff, not a
  free win. A couple of models aren't deployable at our timeout today (Grok timed
  out on 23% of calls; Gemini p90 ~50s).
- **The models split into two camps.** All eight agreed on 193/500 PRs (146
  all-low, 47 all-high). The GPT models lean high; Opus/Gemini/Grok lean low;
  Sonnet sits closest to the middle.

**The honest caveat, and it matters for the enforcement call:** this benchmark
has **no ground-truth labels**. "Majority of models" is not the same as "right."
So this tells us about cost, latency, and agreement — it does **not** prove
accuracy. That's exactly why accuracy is a precondition to enforcing, not
something we're claiming we have today. The next step is to human-label the ~48
PRs where the deployed model disagrees with the majority and score models against
those labels with `replay`.

> TODO (optional): add shadow-mode operating metrics once we have them —
> false-positive/false-negative against human labels, volume/day over the pilot,
> and the accuracy number the enforcement bar gets measured against.

# Options Considered

**Option 1 — Adopt Heimdall: risk-based gating, company-wide rules + an LLM for
intent (the proposal).** Variable, automated review that only sends high-impact
changes to a human, with every decision logged. It answers the auditor's "what
covered this change" question directly and keeps velocity.

**Option 2 — Do nothing / keep blanket manual review.** This doesn't hold up.
It's almost certainly going to be a problem in the upcoming audit cycle, because
today people can self-approve and merge PRs with no second human — that's the
exact gap. And it keeps full review friction on every team, which is what we're
trying to get rid of.

**Option 3 — Buy a third-party tool.** The space is moving too fast — something
that works today might not in three months — and we don't want to commit on price
or contracts right now. Heimdall is cheap to run and built so the classifier can
be swapped as things change, which keeps our options open.

**Option 4 — Per-repo customizable rules.** Rejected on principle (see above):
per-repo tuning collapses into "review everything." Per-repo *sign-off* is
already CODEOWNERS' job.

# Rollout plan

- **Now (advisory/shadow):** Heimdall runs on `getsentry/sentry` and
  `getsentry/getsentry`, rating PRs and writing non-blocking checks/comments, so
  we can gather feedback and the data above. Existing controls stay on in-scope
  repos the whole time.
- **Expand scope:** roll out (advisory first) to all production repos —
  including but not limited to `sentry`, `getsentry`, `ops`, `seer`, `toolkits`.
- **Flip to enforcing** once it's ready, meaning:
  - **Accuracy** validated against human labels (not there yet — see above).
  - **Cost** within an agreed budget.
  - **Coverage** of the agreed high-risk rules.
  - **Warden** boundary sorted so the two don't conflict or double-gate.
- **Timeline:**
  - **Internal target: Jan 1, 2027** — ready to enforce.
  - **Hard deadline: Apr 1, 2027** — applied to in-scope repos, leaving ~3
    months of evidence before the ISO external audit (~July 2027).

> Note: an earlier compliance draft floated Feb 1, 2027 for full implementation.
> The dates above are the Jan 1 internal / Apr 1 hard targets — worth confirming
> before approval.

# Drawbacks

- **LLM non-determinism.** The same PR won't always get the identical rating.
  Failing closed (doubt → high) and the audit log help, but it makes the clean
  "here's our accuracy" story to auditors harder.
- **False negatives.** A high-impact change rated low merges with no second
  human. That's the risk the accuracy bar and the low-risk spot-check sample are
  there to bound — it can't go to zero.
- **Recurring cost + model dependency.** A per-PR spend, and a dependency on
  external providers (availability, latency, price). Swappable classifiers limit
  lock-in but don't remove the dependency.
- **Branch-protection dependency.** The "high risk can't be skipped" guarantee
  lives partly in GitHub branch protection, outside Heimdall, so it has to be set
  and kept right per repo.
- **Auditors might not accept it.** Whether automation-as-control flies, and what
  evidence is enough, is still being worked out with them.

# Unresolved questions

- **What's the accuracy bar for enforcing, and how do we measure it?** The plan is
  to label the disagreement PRs and score with `replay`; the actual threshold is
  TBD.
- **How much context does the classifier need** (truncated diff / file list /
  rules) vs. accuracy and cost — still benchmarking.
- **Which model do we deploy** at enforcement, and is a two-stage setup worth the
  extra misses.
- **The exact in-scope repo list and order**, and how Seer / Cloudflare / MCP map
  into audit scope.
- **Final enforcement dates** (pending confirmation; see Rollout).
- **The Warden boundary** — exactly where Heimdall (business-impact sign-off)
  ends and Warden (integrity/security) begins.

# DACI

<!-- Also mirror these in the PR description per the RFC workflow. -->

- **Driver:** Jeffrey Hung, Michael Kropff
- **Approver:** David Cramer, Dave Rosenthal
- **Contributors:** Gavin Zee, Kedar Vaidya, Jeremy Stanley
- **Informed:** Jessica Rozhin, Greg Pstrucha, Marc Elzweig
