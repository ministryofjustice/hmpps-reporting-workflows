# hmpps-reporting-workflows

Central GitHub Actions **orchestrator** library for HMPPS Digital Prison
Reporting. Covers:

- **Cloud Platform** (Helm apps) — parity with
  [`hmpps-circleci-orb`](https://github.com/ministryofjustice/hmpps-circleci-orb)
- **Modernisation Platform** (Gradle / Python / Terraform backends) — parity with
  [`hmpps-reporting-orb`](https://github.com/ministryofjustice/hmpps-reporting-orb)

Consuming repos hold only thin trigger-stub workflow files. Build / test /
deploy / security job graphs live here. Step-level composites live in
[`hmpps-reporting-actions`](https://github.com/ministryofjustice/hmpps-reporting-actions).
Preprod and production promotions are pinned in
[`hmpps-reporting-releases`](https://github.com/ministryofjustice/hmpps-reporting-releases).

## Versioning

Consumers pin to a semver git tag (e.g. `@v1`), never `@main`. See
[`docs/versioning.md`](docs/versioning.md). Adding a new workflow is
non-breaking and ships on the existing `v1` line.

Pushing to `main` auto-creates the next patch tags via
[`.github/workflows/release.yml`](.github/workflows/release.yml).
Use **workflow_dispatch** for minor/major bumps.

**Backend versioning** uses `semtag` (patch tags via `semtag-version`).
**Frontend** apps use Conventional Commit `vX.Y.Z` when `enable-release-tag`
is on.

## Layout

- `.github/workflows/` — reusable `workflow_call` workflows:
  - **Cloud Platform**
    - `frontend_java_pipeline.yml` — Gradle/Kotlin build/deploy (primary + optional probation)
    - `frontend_node_pipeline.yml` — Node build/deploy (primary + optional probation)
    - `pr_checks.yml` — PR checks (`stack: gradle|node`)
    - `bump_version.yml` — bump shared lib (`stack: gradle|node`); SHA pins live here
    - `generic_release_pipeline.yml` — helm-only promote of an app release tag `vX.Y.Z` (or legacy `Build.<sha>`), no rebuild
    - `release_tag.yml` — creates the app release tag `vX.Y.Z` on main builds
    - `github_release.yml` — publishes the GitHub Release (generated notes) for a stable tag
    - `prune_images.yml` — scheduled clean-up of old feature-build images in GHCR
    - `gradle_validate.yml`, `node_validate.yml`, `helm_lint.yml`,
      `docker_build.yml`, `deploy_env.yml` — primitives
    - `node_integration_tests.yml`, `node_acceptance_tests.yml` — optional Cypress
  - **Modernisation Platform**
    - `backend_gradle_pipeline.yml` — Gradle fat JAR → S3 (+ optional Lambda) for development/test
    - `backend_python_pipeline.yml` — Python zip → S3 (+ optional Lambda) for development/test
    - `backend_s3_sync.yml` — plain file sync (e.g. domains mappings → `dpr-glue-jobs`)
    - `backend_terraform.yml` — plan/apply for development/test only (`validate.tfstate`)
    - `backend_release_pipeline.yml` — board-driven preprod/prod rebuild + publish
    - `security_gradle_owasp.yml` — scheduled Gradle OWASP dependency check
  - `security_*.yml` — proxies wrapping `hmpps-github-actions`
  - `security_drift_check.yml` — upstream pin drift guard
  - `validate.yml` — actionlint, shellcheck, unit tests
- Step building blocks live in `hmpps-reporting-actions`. **Only this repo**
  pins composites to a full commit SHA (MoJ org policy). Apps pin workflows
  `@v1` and never call actions directly — see
  [`docs/versioning.md`](docs/versioning.md#governance-who-pins-what).
- `templates/` — copy-paste thin callers:
  - Cloud Platform: `pipeline-java.yml`, `pipeline-node.yml`, `bump-version.yml`, `release-app.yml`, …
  - Modernisation Platform: `pipeline-backend-gradle.yml`, `pipeline-backend-python.yml`,
    `pipeline-backend-terraform.yml`, `release-backend.yml`, `schedule-backend-owasp.yml`
- `docs/` — versioning / process docs
- `BACKEND_ACTIONS_PIN.md` — temporary `@main` pin note until MP actions are SHA-tagged

## Modernisation Platform

### Environment rule

| Stage | Where it runs |
|-------|----------------|
| development + test | Component repo `pipeline.yml` → `backend_*_pipeline` / `backend_terraform` |
| preprod + production | [`hmpps-reporting-releases`](https://github.com/ministryofjustice/hmpps-reporting-releases) only → component `release.yml` → `backend_release_pipeline` |

Do **not** port `gradle_promote_live`. Do **not** publish preprod/prod from the
component pipeline.

### Supported build types

| Type | Used by | Dev/test workflow | Board `release.type` | Artifact |
|------|---------|-------------------|----------------------|----------|
| `gradle` | jobs, lambdas, tickle, landing-zone, multiphase | `backend_gradle_pipeline` | `gradle` | `*-all.jar` + `vLatest` under `build-artifacts/<app>/jars/` |
| `python` | deltalake monitor | `backend_python_pipeline` | `python` | `*.zip` + `vLatest` under `build-artifacts/<app>/zips/` |
| `terraform` | domains | `backend_terraform` + `backend_s3_sync` | `terraform` | plan/apply; mappings → `dpr-glue-jobs` |
| `thirdparty_artifacts` | thirdparty-components | board only | `thirdparty_artifacts` | jars under `third-party/` |
| `flyway` | transfer callers | board only | `flyway` | invoke migrate Lambda |
| `helm_app` | MI / MI-UI / demo / tools | `frontend_*_pipeline` | `helm_app` | GHCR image, Helm promote only |

`publish-enabled: false` (default) dry-runs S3/Lambda/Terraform until OIDC
roles are live.

### Workflows → actions

```mermaid
flowchart LR
  subgraph workflowsRepo [hmpps-reporting-workflows]
    g[backend_gradle_pipeline]
    p[backend_python_pipeline]
    s[backend_s3_sync]
    t[backend_terraform]
    r[backend_release_pipeline]
    f[frontend pipelines]
  end

  subgraph actionsRepo [hmpps-reporting-actions]
    oidc[configure-aws-oidc]
    pub[publish-s3-artifacts]
    lam[update-lambda-code]
    sem[semtag-version]
    node[setup-node-npm]
    sentry[update-sentry-release-secret]
    ip[prepare-ip-allowlist]
  end

  g --> sem
  g --> oidc
  g --> pub
  g --> lam
  p --> sem
  p --> oidc
  p --> pub
  p --> lam
  s --> oidc
  s --> pub
  t --> oidc
  r --> oidc
  r --> pub
  r --> lam
  f --> node
  f --> sentry
  f --> ip
```

### Domains Terraform state keys

- Component pipeline (dev/test): `digital-prison-reporting/validate.tfstate`
- Releases board (preprod/prod): `digital-prison-reporting/<project>.tfstate`

## Cloud Platform

### Deploy model

One Docker image, **primary** Helm product always. Optional named preset:

```yaml
with:
  enable-probation: true   # uses workflow defaults for chart/envs
  # probation-chart-name: …  # override only if needed
```

Other Java/Node apps leave `enable-probation` false (default). Future products
should be further **named** presets (e.g. activities), not numbered flags.

### Tag-based releases (Node and Java pipelines, opt-in)

With `enable-release-tag: true` (caller grants `contents: write`):

| Build | Git tag | Image tags | GitHub Release | Deploys |
|-------|---------|------------|----------------|---------|
| `main` (deploy-ref) | `vX.Y.Z` (patch bump, starts `v1.0.0`) | `Build.<sha>`, `vX.Y.Z`, `latest` | yes, notes generated, after the image is pushed | dev/test (+ preprod/prod only if `deploy-preprod-prod: true`) |
| feature branch | none | `Build.<sha>`, `rc-<branch>-<run>` | no | dev/test (per `deploy-*-on-feature-branches`) |

Deploys use the stable tag or RC label as the image tag (same image as
`Build.<sha>`); chart and values come from the commit being built.

**Version bumps (Conventional Commits).** The next stable version is worked
out from the commits merged since the previous stable tag
(`version-bump-strategy: conventional`, the default):

| Commit / PR title (squash merge) | Bump | Example |
|----------------------------------|------|---------|
| `fix: …`, `chore: …`, `docs: …`, `deps: …`, or anything else | patch | `v1.4.2` -> `v1.4.3` |
| `feat: …` / `feat(scope): …` | minor | `v1.4.2` -> `v1.5.0` |
| `feat!: …` / `fix(api)!: …`, or a `BREAKING CHANGE:` footer | major | `v1.4.2` -> `v2.0.0` |

The highest bump wins when several commits are merged. Unprefixed commits
fall back to patch, so nothing blocks a release. To keep it reliable:

- squash-merge PRs with the **PR title** as the commit message (repo
  settings), so one PR is one Conventional Commit on `main`;
- turn on the PR title check in `pull-request.yml`:

  ```yaml
  uses: ministryofjustice/hmpps-reporting-workflows/.github/workflows/pr_checks.yml@v1
  with:
    require-conventional-title: true   # fails PRs whose title isn't "type(scope)!: summary"
  ```

  Allowed types: `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `test`,
  `build`, `ci`, `style`, `revert`, `deps`. The check's summary shows the
  bump the PR will cause.

`version-bump-strategy: patch` keeps always-patch. For a one-off override,
tag the `main` commit by hand and re-run its pipeline (see
[`docs/versioning.md`](docs/versioning.md#app-release-tags-consumer-repos)).

**Stable-only promotion.** Set `deploy-preprod-prod: false` so preprod/prod
are reached only through the releases repo. A release pins only the tag. The
app's `release.yml` ([template](templates/release-app.yml)) is dispatched
**on `main`** with `release-tag: vX.Y.Z`; `generic_release_pipeline`:

- for protected environments (anything not in `unprotected-environments`,
  default `dev test probation-dev probation-test`) requires a strict
  `vX.Y.Z` with a **published, non-prerelease GitHub Release**;
- verifies the git tag and image, and `deploy_env` checks out the tag, so
  image, Helm chart and `values-<env>.yaml` all come from the same commit.

Dispatching on `main` (not on the tag) is required because Cloud Platform
GitHub Environments only allow branch patterns.

**Rollback.** Preprod/prod: a release PR switching `tag:` to an older stable
version. Dev/test: run `release.yml` with an older `release-tag`, or with
`app-version: rc-…` + `checkout-ref: <sha>` for an earlier feature build
(`helm rollback` for emergencies). Dev/test rollbacks last until the next build.

**Image clean-up.** GHCR has no retention policy; call `prune_images.yml` on
a schedule. It deletes only versions older than N days whose tags are all
`Build.*`/`rc-*`, never `vX.Y.Z`/`latest` or untagged (multi-arch) manifests.
Defaults to dry-run; the repo's Actions access on the package needs Admin.

App tags (`v*`) are the release pins. `bump_version` can optionally create
`Lib-v*` bookmarks when a caller sets `create-lib-tag: true` (default off).
See [`hmpps-reporting-releases`](https://github.com/ministryofjustice/hmpps-reporting-releases)
for the releases board (Cloud Platform + Modernisation Platform).

### Optional Sentry (primary deploys)

Matches CircleCI MI-UI `update_sentry_git_ref_secret`: before each **primary**
Helm deploy, optionally patch a Kubernetes secret key (default
`RELEASE_GIT_SHA`) with the raw git SHA of the artifact being deployed
(`Build.<sha>` → `<sha>`). Probation deploys are never patched (same as
CircleCI).

Cloud Platform Terraform does **not** create or manage the Sentry secret; it
must already exist in the target namespace.

```yaml
with:
  enable-sentry: true
  sentry-secret-name: hmpps-digital-prison-reporting-mi-ui-sentry
```

Defaults keep Sentry off for existing consumers (non-breaking).

Docker builds optionally mount BuildKit secret `SENTRY_AUTH_TOKEN` (via
`secrets: inherit`) for apps whose Dockerfile uploads source maps. Leave the
secret unset to skip upload.
### IP allowlists (required for VPN access)

`deploy_env` expands `generic-service.allowlist.groups` (e.g. `internal`) using
the same mechanism as CircleCI `hmpps-circleci-orb` / `deploy_env.sh`:

1. Reads org-level Actions **variables** published org-wide by
   [`hmpps-ip-allowlists`](https://github.com/ministryofjustice/hmpps-ip-allowlists):
   `vars.HMPPS_IP_ALLOWLIST_GROUPS_YAML_GZ` (+ optional
   `vars.HMPPS_IP_ALLOWLIST_GROUPS_VERSION`). These are picked up
   automatically — no per-repo setup.
2. Else fetches `ip-allowlist-groups.yaml` via `gh api` (needs a token that
   can read that internal repo — set secret `IP_ALLOWLISTS_GITHUB_TOKEN` if
   `GITHUB_TOKEN` cannot).
3. Fails the deploy if neither source works (prevents silently shipping an
   ingress without VPN/internal CIDRs).

Without this, Helm only applies literal CIDRs from values files and nginx
ingress returns **403** for MoJ VPN users (port-forward still works).

### Not carried over from CircleCI

- **Jira deployment updates (`jira_update`)** — since orb v8, `jira/notify`
  needs `pipeline_id` / `pipeline_number`, otherwise it updates nothing
  ([release note](https://github.com/ministryofjustice/hmpps-circleci-orb/blob/main/release-notes/8.x.md#800)).
  MI, MI-UI and dpr-tools never passed them, so this was already a no-op and
  isn't ported. If needed later, `deploy_env`'s `environment:` creates GitHub
  Deployments that the GitHub for Jira app can sync.

## App stub convention

Every consuming app uses the same filenames:

```text
.github/workflows/
  pipeline.yml        # push / workflow_dispatch
  pull-request.yml    # pull_request (Cloud Platform) / keep existing DE checks (Python)
  schedule.yml        # scheduled security (OWASP where enabled)
  bump-version.yml    # optional: workflow_dispatch → bump_version.yml@v1
  release.yml         # releases board dispatch only (helm_app or backend)
```

Copy from `templates/`, fill repo-specific `with:` inputs, pin `@v1`.
Do not put `hmpps-reporting-actions` SHAs in app stubs.

## Related

- Actions: `ministryofjustice/hmpps-reporting-actions`
- Releases board: `ministryofjustice/hmpps-reporting-releases`
- CircleCI (Cloud Platform): `ministryofjustice/hmpps-circleci-orb`
- CircleCI (Modernisation Platform): `ministryofjustice/hmpps-reporting-orb`
