- Start Date: 2026-03-27
- RFC Type: decision
- RFC PR: https://github.com/getsentry/rfcs/pull/157
- RFC Status: approved

# Summary

This RFC proposes adopting distroless (minimal) base Docker images across Sentry's containerized applications, replacing the standard Debian-based images currently in use. A distroless image contains only the application and its runtime dependencies — no shell, no package manager, no standard Linux utilities. This significantly reduces image size and the number of OS-level packages that can be exploited or need to be tracked for vulnerabilities. The goals of this initiative are: (1) migrate the most important services to distroless, and (2) establish distroless as the default baseline for all new containerized services going forward.

We had an internal TSC talk about this, see [Notion](https://www.notion.so/sentry/3208b10e4b5d8086a18ff52013025b3a).

# Motivation

Standard base images (e.g. `python:3.x-slim`, `node:24-slim`) ship with hundreds of OS packages that the application itself never uses. These packages:

- Expand the attack surface — each package is a potential vulnerability vector.
- Add ongoing maintenance burden — every new CVE in an unused package still requires triage and remediation.
- Increase image size — more packages mean more storage, more bandwidth to pull images, and slower deployments.

Switching to distroless addresses all three problems at once. The security benefit is structural: there are simply fewer things that can go wrong, regardless of whether any given CVE is actually exploitable in our environment.

# Background

A **distroless** image is a Docker image stripped down to the bare minimum needed to run a specific language runtime. The concept was introduced by Google and has since been adopted broadly. Key properties:

- No shell (`/bin/sh`, `bash`, etc.)
- No package manager (`apt`, `pip` system-wide, etc.)
- No standard Linux utilities (`curl`, `wget`, `ls`, etc.)
- Only the application binary/runtime and its direct OS-level dependencies

This makes the image unsuitable as a general-purpose Linux environment, which is exactly the point: an attacker who finds a way in cannot easily pivot or execute arbitrary commands.

Note that Alpine Linux, while smaller than Debian, is not distroless — it still ships a shell, a package manager (`apk`), and general-purpose utilities. It reduces image size but does not meaningfully reduce the attack surface in the same way.

There are several providers of distroless-style images. The main options evaluated are covered in [Options Considered](#options-considered).

# Supporting Data

## Chartcuterie (Node.js)

| Base image | Uncompressed size | OS packages | OS vulns (C/H/M/L) |
|---|---|---|---|
| `node:24.14.0-slim` | 1.47 GB | 288 | 1455 (3/148/659/644) |
| `dhi.io/node:24-debian13` | 287 MB | 12 | 10 (0/1/2/7) |

**5× smaller image, 99% fewer OS vulnerabilities.**

See: https://github.com/getsentry/chartcuterie/pull/216

## Snuba (Python)

| Base image | Uncompressed size | OS vulns |
|---|---|---|
| Debian slim | 2.96 GB | 949 |
| Google Distroless | 517 MB | 114 |
| Docker Hardened Images | 528 MB | 20 |

See: https://github.com/getsentry/snuba/pull/7753, https://github.com/getsentry/snuba/pull/7821

## Adoption

Status on 2026-12-16. Each entry names the runtime base in the default branch and the PRs that moved it.

**Python, on DHI `python`:**
- Reload: [reload#340](https://github.com/getsentry/reload/pull/340)
- Usage Accountant: [usage-accountant#62](https://github.com/getsentry/usage-accountant/pull/62)
- Sentry Analytics: [sentry-analytics#26](https://github.com/getsentry/sentry-analytics/pull/26)
- Snuba: [snuba#7753](https://github.com/getsentry/snuba/pull/7753), [snuba#7821](https://github.com/getsentry/snuba/pull/7821). The DHI image is the only Snuba image since [snuba#8301](https://github.com/getsentry/snuba/pull/8301).
- getsentry: distroless target in [getsentry#22530](https://github.com/getsentry/getsentry/pull/22530), deployed to every region by [getsentry#23249](https://github.com/getsentry/getsentry/pull/23249), and to migrations and jobs by [getsentry#23428](https://github.com/getsentry/getsentry/pull/23428). The Dockerfile's last (default) stage is still the Debian image.
- Self-hosted Sentry: published as `nightly-distroless` next to the default Debian image ([sentry#126030](https://github.com/getsentry/sentry/pull/126030)).
- Launchpad: [launchpad#775](https://github.com/getsentry/launchpad/pull/775), the only image since [launchpad#787](https://github.com/getsentry/launchpad/pull/787)
- Super Big Consumers: [super-big-consumers#556](https://github.com/getsentry/super-big-consumers/pull/556), the only image since [super-big-consumers#562](https://github.com/getsentry/super-big-consumers/pull/562)
- Release Registry: [sentry-release-registry#257](https://github.com/getsentry/sentry-release-registry/pull/257)
- ops images: geoipupdate ([ops#26492](https://github.com/getsentry/ops/pull/26492)), coop2sentry ([ops#25187](https://github.com/getsentry/ops/pull/25187))

**Python, on Google Distroless:** gocd-mcp ([gocd-mcp#12](https://github.com/getsentry/gocd-mcp/pull/12)) and argocd-mcp build on DHI `-dev` and run on `python3-debian13`. devinfra-mcp ([devinfra-mcp#53](https://github.com/getsentry/devinfra-mcp/pull/53)) and sentry-github-actions-app ([sentry-github-actions-app#166](https://github.com/getsentry/sentry-github-actions-app/pull/166)) run a uv-installed Python on `cc-debian13`.

**Node.js, on DHI `node`:**
- Chartcuterie: [chartcuterie#216](https://github.com/getsentry/chartcuterie/pull/216)
- eng-pipes: [eng-pipes#1061](https://github.com/getsentry/eng-pipes/pull/1061)
- gocd-deployment-visualizer: [gocd-deployment-visualizer#364](https://github.com/getsentry/gocd-deployment-visualizer/pull/364)
- deploy-tools frontend

**Rust and Go, on DHI `static`:**
- Relay: Google Distroless in [relay#4940](https://github.com/getsentry/relay/pull/4940), DHI in [relay#6335](https://github.com/getsentry/relay/pull/6335)
- Objectstore: Google Distroless in [objectstore#65](https://github.com/getsentry/objectstore/pull/65), DHI in [objectstore#738](https://github.com/getsentry/objectstore/pull/738)
- Symbolicator: Google Distroless in [symbolicator#1791](https://github.com/getsentry/symbolicator/pull/1791), DHI in [symbolicator#2132](https://github.com/getsentry/symbolicator/pull/2132)
- Conduit: Google Distroless in [conduit#12](https://github.com/getsentry/conduit/pull/12) and [conduit#17](https://github.com/getsentry/conduit/pull/17), DHI in [conduit#105](https://github.com/getsentry/conduit/pull/105)
- Vroom: [vroom#715](https://github.com/getsentry/vroom/pull/715), the only image since [vroom#734](https://github.com/getsentry/vroom/pull/734)
- Uptime Checker: a separate `Dockerfile.distroless` variant ([uptime-checker#547](https://github.com/getsentry/uptime-checker/pull/547)); the default image is still Alpine.
- Teapot: [teapot#8](https://github.com/getsentry/teapot/pull/8)
- ops images: pgbouncer ([ops#26014](https://github.com/getsentry/ops/pull/26014)), veneur ([ops#26024](https://github.com/getsentry/ops/pull/26024)), Datadog Agent ([ops#26200](https://github.com/getsentry/ops/pull/26200)), envoy_stats_adapter

**Rust and Go, on Google Distroless:** Tempest ([tempest#166](https://github.com/getsentry/tempest/pull/166), [tempest#204](https://github.com/getsentry/tempest/pull/204)), Synapse, sentry-envoy-injector, sentry-ebpf, sentry-arcade, kube-sts-reconciler.

# Options Considered

## Option 1: Docker Hardened Images (dhi.io) — recommended

Docker Hardened Images (DHI) are minimal, hardened base images published by Docker Inc.

**Pros:**
- Apache 2.0 license — no restrictions for self-hosted use
- Full tag support (pinnable versions, not just `:latest`)
- Fast updates: e.g. `dhi.io/python:3.13-debian13` tracks `3.13.x` with regular patch releases
- Available for Python, Node.js, and other runtimes we use

**Cons:**
- Pulling from `dhi.io` directly requires a Docker login — resolved by our public pull-through mirror on GCP Artifact Registry at `us-docker.pkg.dev/sentryio/dhi-mirror`, which serves the `python`, `node`, and `static` images without authentication ([getsentry/ops#21183](https://github.com/getsentry/ops/pull/21183), allowlist in [`dhi_mirror.tf`](https://github.com/getsentry/ops/blob/master/terraform/sentryio/artifact-registry/dhi_mirror.tf))
- DHI layers are zstd-compressed, which Docker before 23.0 cannot unpack — see [Build system compatibility](#build-system-compatibility)

## Option 2: Google Distroless

Google's original distroless images at `gcr.io/distroless/`.

**Pros:**
- Apache 2.0 license
- Well-established, widely used

**Cons:**
- Slower upstream updates: e.g. `distroless/python3-debian13` lagged behind the latest Python patch release
- Limited tag granularity for some runtimes

The first wave of Rust migrations (Relay, Objectstore, Conduit, Symbolicator, Tempest) used it. All of them except Tempest have since moved to DHI `static`. Google Distroless remains in use where listed under [Adoption](#adoption).

## Option 3: Chainguard Images

**Pros:**
- Very minimal and hardened

**Cons:**
- Free tier only supports `:latest` tag — pinning specific versions requires a paid subscription
- Licensing restrictions affect self-hosted deployments

Not suitable given our self-hosted distribution requirements.

## Option 4: Wiz OS

**Pros:**
- Hardened base images

**Cons:**
- Vendor lock-in
- Licensing issues for self-hosted

Not suitable for the same reasons as Chainguard.

## Option 5: Do nothing

Keep using standard slim images, continue triaging CVEs in packages we do not use.

This is not a good use of engineering time and leaves unnecessary attack surface in place.

# Image conventions

These are the rules that the migrated Python and Node.js services share. They are the canonical form of this decision for new and migrated images. The jstack `distroless` standard applies them; change both together.

- **Base images.** Build `FROM us-docker.pkg.dev/sentryio/dhi-mirror/<python|node>:<version>-debian13-dev` and run `FROM` the same tag without `-dev`. Do not pull from `dhi.io` or Docker Hub. Rust and Go binaries run on `dhi-mirror/static:<date>-glibc-debian13`.
- **One version.** Pin the exact runtime version, such as `3.14.11` or `24.24.0`, once in an `ARG` that both stages use. Keep it equal to the repository's version file, such as `.python-version` or `.node-version`.
- **Two stages.** The build stage installs dependencies, compiles, and drops development dependencies. The runtime stage only copies results with `COPY --from`. Python copies a virtual environment created at a fixed path, such as `/.venv`, with the base image's interpreter. DHI Python lives in `/usr/bin`, not `/usr/local/bin`. Node.js runs `npm prune --omit=dev` (or the pnpm equivalent) and copies `node_modules` and the build output, with `NODE_ENV=production`.
- **Non-root.** Run as the base image's non-root user, `nonroot` (uid 65532) for Python and `node` for Node.js, and say so with `USER`. Leave copied code root-owned unless the process writes to it.
- **No shell.** `ENTRYPOINT`, `CMD`, and every `RUN` in the runtime stage use exec form. Read configuration from the environment in the application, not through shell expansion. Port shell entrypoint scripts to the application's language.
- **Smoke test.** The runtime stage runs at least one exec-form `RUN` that starts the copied environment, such as the application's CLI or an import of its server, so a broken interpreter path or missing library fails the build. A test target built `FROM` the runtime stage is not the last stage, so the runtime image stays the default target.
- **Explicit OS dependencies.** Copy each shared library, font, or data file that the runtime image lacks from the build stage, and name why.
- **Probes.** Health checks and lifecycle hooks call an application subcommand or an HTTP or gRPC endpoint, never `sh -c`.
- **Build with BuildKit.** Build with `docker buildx`, never the classic `docker build` of Docker before 23.0. Publish gzip-only layers only when a consumer runs Docker before 23.0.

# Drawbacks

## Debugging is harder

Distroless containers have no shell. You cannot `exec` into a running container and run arbitrary commands. Debugging requires:

- Attaching an ephemeral debug container with a shell to the running pod (e.g. [`sentry-kube debug`](https://github.com/getsentry/sentry-infra-tools/blob/main/sentry_kube/cli/debug.py), which uses the getsentry `-debug` image since [sentry-infra-tools#276](https://github.com/getsentry/sentry-infra-tools/pull/276))
- Using application-level tooling (e.g. interactive shells provided by the framework) rather than OS-level tools, e.g. `getsentry shell`
- Investing in proper observability (logs, metrics, tracing) instead of ad-hoc inspection

## Runtime dependencies can be surprising

Applications sometimes rely on OS-level packages in ways that are not obvious from the code — fonts, shared libraries, locale data, CA certificates, etc. These need to be identified before or during migration.

**Example:** The Chartcuterie migration surfaced a missing fonts dependency ([chartcuterie#215](https://github.com/getsentry/chartcuterie/pull/215)) that caused a runtime failure. The fix was straightforward once identified, but it required a production incident to discover it. Smoke tests on the built image, or comprehensive self-hosted test runs, would catch these earlier.

## Build system compatibility

DHI images use zstd-compressed layers, and Docker added zstd support in 23.0. The classic `docker build` in Cloud Build's default `gcr.io/cloud-builders/docker` image (Docker 20.10.24) fails on them with `archive/tar: invalid tar header`, which forced [relay#6234](https://github.com/getsentry/relay/pull/6234) to revert. Two fixes are in use:

- Build with BuildKit through `docker buildx` and a `docker-container` builder, in GitHub Actions or in Cloud Build ([eng-pipes#1066](https://github.com/getsentry/eng-pipes/pull/1066)). `gcr.io/cloud-builders/docker:29` ships a current Docker CLI and buildx. Cloud Build configs push with `docker buildx build --push` and do not load the image into the step's Docker daemon ([helios#25](https://github.com/getsentry/helios/pull/25), [sentry-release-registry#258](https://github.com/getsentry/sentry-release-registry/pull/258), [super-big-consumers#570](https://github.com/getsentry/super-big-consumers/pull/570)).
- Publish gzip-only layers for consumers that still run Docker before 23.0. [action-build-and-push-images#21](https://github.com/getsentry/action-build-and-push-images/pull/21) does this for every image it publishes, for Cloud Build's Docker 20.10 daemon. The remaining consumer is organization relocation validation: `CLOUDBUILD_YAML_TEMPLATE` in getsentry/sentry `src/sentry/relocation/utils.py` runs self-hosted `master` with `install.sh` and `docker compose` on the Cloud Build worker's daemon. Self-hosted keeps `MIN_DOCKER_VERSION` at 19.03.6 for the same reason ([self-hosted#4666](https://github.com/getsentry/self-hosted/pull/4666) reverts the 23.0 minimum from [self-hosted#4664](https://github.com/getsentry/self-hosted/pull/4664)). Remove the forced gzip when relocation validation no longer runs on Cloud Build. An image whose only consumers support zstd, such as Cloud Run services, does not need it.

# Resolved questions

- **Long-term commitment to DHI:** Despite Docker Inc having a history of unexpected licensing and policy changes (Hub rate limiting, Desktop licensing, etc.), DHI was recently made public under Apache 2.0, and a rollback of that decision seems unlikely. If needed, Google Distroless is a practical drop-in fallback — it lags a few patch versions behind but is otherwise compatible. Other solutions may also emerge over time. We can go with DHI images as a default.
- **Image freshness:** Migrating to distroless is not a one-time fix — base images still need to be updated as new runtime patch versions are released. Corresponding product teams are responsible for bumping base image versions in line with their application's requirements and compatibility constraints.
- **Smoke tests / image validation in CI:** Run a smoke test against the built runtime image before publishing. Most migrated images do this in the Dockerfile with an exec-form `RUN` in the runtime stage, such as `RUN ["node", "smoketest.js"]` (Chartcuterie), `RUN ["flask", "routes"]` (Release Registry), or `RUN ["sentry", "help"]` (getsentry). Launchpad runs its whole test suite in an image built `FROM` the runtime stage ([launchpad#778](https://github.com/getsentry/launchpad/pull/778)).
- **Probes and hooks without a shell:** Liveness probes, readiness probes, and `preStop` hooks cannot use `sh -c`. Services add `healthcheck` and `drain` subcommands instead, such as [relay#5044](https://github.com/getsentry/relay/pull/5044), [vroom#683](https://github.com/getsentry/vroom/pull/683), [arroyo#580](https://github.com/getsentry/arroyo/pull/580), and [taskbroker#814](https://github.com/getsentry/taskbroker/pull/814). Shell entrypoint scripts were ported to Python ([sentry#125892](https://github.com/getsentry/sentry/pull/125892), [snuba#8500](https://github.com/getsentry/snuba/pull/8500)).
- **Standardizing the dev variant:** The `-dev` variant of DHI images (which includes a shell and debugging tools) is useful for development builds and troubleshooting. For multi-stage Dockerfiles, we should use `-dev` at build time and the minimal image at runtime. Some services also publish a debug image on `-dev` with the same application, such as the eng-pipes `debug` target, the Snuba `application-debug` target, and the getsentry `-debug` tag.
- **Public mirrors for anonymous access:** Pulling directly from `dhi.io` requires a Docker login, which would be disruptive for self-hosted users and complicate CI pipelines and local image builds for contributors. We now maintain a public pull-through mirror on GCP Artifact Registry at `us-docker.pkg.dev/sentryio/dhi-mirror` (`python`, `node`, and `static`, unauthenticated). It transparently caches from `dhi.io` on demand, so downstream consumers need no login and no hand-maintained mirroring pipeline. Code search finds no Dockerfile that still pulls from the earlier manual GHCR mirror in getsentry/dhi. See [getsentry/ops#21183](https://github.com/getsentry/ops/pull/21183).
