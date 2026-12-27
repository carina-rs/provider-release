# Carina provider release

Shared build, GitHub release, signing, publish, and yank components for
[Carina](https://github.com/carina-rs/carina) providers. See
[`examples/release.yml`](examples/release.yml) for a generic third-party caller
workflow.

## Why the pipeline is split

The build runs as a reusable workflow, but signing and registry publish/yank run as
composite actions inside the provider repository's own release jobs. A reusable
workflow would make its workflow identity this repository's workflow. In contrast,
a composite action keeps the caller job's OIDC `job_workflow_ref` and the Fulcio
certificate SAN as
`<provider repo>/.github/workflows/release.yml@refs/tags/vX`.

That identity is part of the registry's trusted-publisher check and the signer that
clients pin. See the registry [publish API design](https://github.com/carina-rs/registry/blob/main/docs/publish-api-design.md#oidc-%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E5%85%83%E3%81%AE%E8%AA%8D%E8%A8%BC)
and protocol [§3, "Signer identity"](https://github.com/carina-rs/registry/blob/main/docs/protocol.md#signer-identity).
The registry signature is therefore never made in the reusable build workflow.

The build workflow does create a GitHub artifact attestation for the WASM and the
docs bundle, in a separate `attest` job. There the reusable workflow's identity is
the one we want: the attestation's signer is this repository's
`.github/workflows/build.yml`. See [Artifact attestation](#artifact-attestation).

## Caller contract

The provider repository must:

- expose a Cargo package and binary whose names are the `provider` input;
- commit `Cargo.lock` and a `.github/wasm-toolchain` file containing a single
  exact Rust version, such as `1.95.0`, as described below;
- copy
  [`scripts/docs-bundle.py`](https://github.com/carina-rs/carina-provider-aws/blob/main/scripts/docs-bundle.py),
  keep its `build <archive>` command, set `GENERATED_DOCS`
  to your docs directory, and adjust its `generated-docs/aws` error messages. It
  reads `docs/registry/index.md` as the bundle's index page (provide it or change
  `INDEX_SOURCE`). The build workflow validates the archive with the registry's own
  [`carina-docs-bundle` checker](https://github.com/carina-rs/carina-docs-bundle),
  pinned to the revision the deployed registry uses.
  A bundle may also carry an optional root `services.json` that groups the
  pages by service for the docs sidebar; see the registry protocol,
  ["Documentation source: the docs bundle"](https://github.com/carina-rs/registry/blob/main/docs/protocol.md#documentation-source-the-docs-bundle).
  A bundle without it is shown with a flat Resources and Data Sources list;
- provide `docs-generate` for release builds, which generates the docs and should
  fail when committed generated files are stale;
- grant the attestation permissions on the release job that calls `build.yml`, as
  described in [Artifact attestation](#artifact-attestation);
- define a GitHub environment named `release` and restrict it to `v*` tags; and
- configure the provider's
  [trusted-publisher entry](https://github.com/carina-rs/registry/blob/main/docs/publish-api-design.md)
  in `release-tag-environment` mode with environment `release`, pointing to the
  caller's `.github/workflows/release.yml`.

The release workflow should trigger on `v*` tag pushes and reserve manual dispatch
for yank. Dispatch yank with the `v<version>` tag selected as the workflow ref; the
environment and the tag check reject branches. The `provider` value is also the
artifact prefix, so the Cargo binary and release files use the same name.

### Artifact attestation

For release builds (`wasm-only: false`), `build.yml` attests the WASM and the docs
bundle with [`actions/attest`](https://github.com/actions/attest) after both are
built. The job that calls it must grant:

```yaml
permissions:
  contents: read
  id-token: write
  attestations: write
```

Without them the `attest` job fails, and the GitHub release is not created.
`wasm-only` calls skip the job and need only `contents: read`, so CI does not catch
a missing grant: add it in the same PR that bumps the SHA. A re-run uses the
workflow file of the tag and cannot pick up a later fix.

GitHub offers artifact attestations for public repositories on all current plans;
a private or internal provider repository needs GitHub Enterprise Cloud.

To check a file downloaded from a provider's GitHub release, look up the commit of
the release tag, then require that tag, that commit and this build workflow:

```bash
commit=$(gh api repos/<owner>/<provider repo>/commits/v<version> --jq .sha) &&
gh attestation verify <provider>-v<version>.wasm \
  --repo <owner>/<provider repo> \
  --source-ref refs/tags/v<version> \
  --source-digest "$commit" \
  --signer-workflow carina-rs/provider-release/.github/workflows/build.yml
```

The docs bundle, `<provider>-v<version>-docs.tar.gz`, is checked the same way. Keep
the `&&`: if the lookup fails, `$commit` can be empty, and gh skips the check for an
empty digest. The registry does not use this attestation; it checks the cosign
signature made by `publish`.

### Re-runs

Re-running only the failed publish job is safe if nobody has used "Re-run all jobs"
first. Do not use "Re-run all jobs" for a tag: when rebuilt bytes differ, the
workflow fails in Create Release by design and publish does not run. The tag's
assets were uploaded from an earlier build and are never replaced. If the registry
already has this version, nothing needs to be done; otherwise cut a new version.
The rebuilt files are attested before that failure, so a valid attestation shows
that this workflow built a file from the tag, not that the file was released.

Re-running only a failed `attest` job is safe: it reuses the checksums of the files
already built in that run.

Callers must keep the `release-${{ github.ref }}` concurrency group from
[`examples/release.yml`](examples/release.yml), because the asset check and upload
are not atomic across concurrent runs for the same tag.

### WASM toolchain

The caller repository's `.github/wasm-toolchain` is the only source of the WASM
Rust toolchain version. Commit a single line containing an exact `X.Y.Z` version:

```text
1.95.0
```

Missing or empty files, multiple lines, channel names (`stable`, `beta`, or
`nightly`), and other version formats fail with an error. There is no toolchain
input or fallback. The WASM job exports this version as `RUSTUP_TOOLCHAIN`, so it
takes precedence over the caller's toolchain files and rustup overrides. The
workflow prints `rustc -V` and `cargo -V` and fails if rustc's version does not
match the file. It builds the selected package with
`cargo build --locked --release --target wasm32-wasip2 -p "$PROVIDER"`, then
optimizes it with vela installed from its pinned revision using
`cargo install --locked` and the same exact toolchain.

## Example

Use [`examples/release.yml`](examples/release.yml) as the generic third-party
caller template; replace its artifact prefix, registry name and namespace, the
`docs-generate` script, and all-zero SHA.

### CI

Call the same build workflow from the provider's CI with `wasm-only: true` to skip
the docs job. Pin CI and Release to the same provider-release commit so both use
the same build command, toolchain file, and optimizer. The registry name and
namespace inputs remain required for WASM-only calls.

```yaml
name: CI

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build-wasm:
    # Use the same full commit SHA as the release workflow.
    uses: carina-rs/provider-release/.github/workflows/build.yml@0000000000000000000000000000000000000000
    with:
      provider: carina-provider-example
      name: example
      namespace: your-namespace
      wasm-only: true
      wasm-artifact-name: provider-wasm
      wasm-file-name: provider.wasm
```

The optional naming inputs let CI keep a fixed file name even when a branch name
contains `/`. Release callers should omit these inputs to retain the names
expected by the GitHub release and publish actions: artifact
`${provider}-wasm`, containing `${provider}-${GITHUB_REF_NAME}.wasm`.

## Pinning

Reference this repository by a full 40-character commit SHA, never by a branch or
tag. A SHA makes reviewed release code immutable and prevents a moved ref from
changing what runs in a privileged caller job. Replace the all-zero placeholder in
the example only after reviewing the target commit's diff. Before bumping, confirm
the SHA is reachable from `carina-rs/provider-release`'s `main`; a SHA from a fork
can also resolve in `uses:`. For example, use the GitHub compare view for
`main...<sha>` and require it to show the SHA as identical to or behind `main`.

## Inputs

### `.github/workflows/build.yml`

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `provider` | yes | — | Cargo package and binary name, and artifact prefix |
| `name` | yes | — | Registry provider name |
| `namespace` | yes | — | Registry namespace |
| `wasm-only` | no | `false` | Skip the docs job and build only WASM |
| `wasm-artifact-name` | no | `''` → `${provider}-wasm` | WASM upload artifact name |
| `wasm-file-name` | no | `''` → `${provider}-${GITHUB_REF_NAME}.wasm` | Packaged WASM file name |
| `docs-generate` | no | `''` | Bash script that generates and verifies docs; required when `wasm-only` is `false` |

### `github-release/action.yml`

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `provider` | yes | — | Artifact prefix |

### `publish/action.yml`

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `provider` | yes | — | Artifact prefix |
| `name` | yes | — | Registry provider name |
| `namespace` | yes | — | Registry namespace |

### `yank/action.yml`

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `name` | yes | — | Registry provider name |
| `namespace` | yes | — | Registry namespace |

## Security

Every component in this repository, including the reusable `build.yml`, is part of
the signed release's trusted computing base. `publish` signs whatever artifacts the
build uploads, so a compromised build can upload malicious WASM that is then signed
under the caller's own `.github/workflows/release.yml` identity. `github-release`
runs with `contents: write` and can rewrite the caller's GitHub release. `publish`
and `yank` can publish or yank any version of that one provider.

Composite actions run with the caller job's permissions, environment variables,
`GITHUB_TOKEN`, and OIDC request credentials. In a job with `id-token: write`, any
action can therefore mint a registry OIDC token for that provider. Pin this
repository by full commit SHA. Nothing from a new revision reaches a caller until
the caller bumps that SHA; review the full diff of all components before doing so.
Keep `id-token: write` off the GitHub release job. The job that calls `build.yml`
grants it for a release, but inside `build.yml` only the `attest` job receives it;
the jobs that run provider code are limited to `contents: read`. The registry audience
and write endpoints are fixed by the actions so a registry-scoped token cannot be
redirected to another host.
