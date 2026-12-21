# publisher-vscode

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-vscode?label=version&color=blue)](https://github.com/SemRels/publisher-vscode/releases/latest)
[![CI](https://github.com/SemRels/publisher-vscode/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-vscode/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-vscode)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-vscode/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-vscode)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-vscode)](https://api.reuse.software/info/github.com/SemRels/publisher-vscode)

Publishes an existing VSIX using `vsce publish --packagePath`. Install a current
`@vscode/vsce` with trusted-publishing support and make `vsce` available on
`PATH`.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-vscode`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/publisher-vscode
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-vscode/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/publisher-vscode:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/publisher-vscode:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/publisher-vscode/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The image is distroless and contains only the plugin binary, so it does not
include `vsce` (Node.js). Use the native binary where `vsce` is installed.

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-vscode"
    phase: release
    args:
      file: dist/extension.vsix
      auth: oidc
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Required | Path to the VSIX file to publish. | - |
| `auth` | `SEMREL_PLUGIN_AUTH` | Optional | Authentication method: `oidc` (GitHub Actions trusted publishing) or `azure` (Azure credential). | `oidc` |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version; a leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Used when `SEMREL_VERSION` is empty; a leading `v` is removed. |
| `SEMREL_DRY_RUN` | Boolean. When true, the plugin validates its inputs and prints the command instead of running it. An unparsable value is an error. |

## Behavior

Configure the corresponding Marketplace publisher trust and CI identity
beforehand. `VSCE_PAT` is removed from the child process to avoid conflicting
with the selected trusted authentication method.

The release version must be numeric `X.Y.Z`; SemVer prereleases and build
metadata are not supported. Marketplace prereleases use numeric versions and
must be marked when building the VSIX. The embedded package and VSIX manifests
must agree on identity and release version.

With `SEMREL_DRY_RUN=true` the plugin validates the archive and prints the
command without calling `vsce` or publishing. Actual publishing requires an
appropriately configured Marketplace account.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-vscode/
