# Backend actions pin

MoJ policy: composite actions must be pinned to a **full commit SHA**.

Until `hmpps-reporting-actions` publishes a release that includes the Modernisation
Platform actions (`configure-aws-oidc`, `publish-s3-artifacts`, `update-lambda-code`,
`semtag-version`), the backend workflows temporarily reference `@main`.

After that release:

1. Note the full SHA of the actions tag (e.g. `v1.1.0`).
2. Replace every
   `ministryofjustice/hmpps-reporting-actions/actions/<name>@main`
   in `.github/workflows/backend_*.yml` with
   `...@<fullsha> # v1.1.0`.
3. Remove this note.
