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
`semrel-plugin-publisher-vscode`. Semrel starts the binary and talks to it
over the semrel gRPC plugin protocol: the plugin receives the release context
and its `args:` from `.semrel.yaml` and reports the result back to semrel.
Install the binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

The plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and serves `PublisherPlugin.Publish`. It requires a semrel
core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
`SEMREL_*` environment/stdout/exit-code protocol is no longer supported:
running the binary directly prints a hint and exits with code 2. Use
`plugin --version` to print the plugin version.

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

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table in the environment semrel
runs in (for example in your CI environment). `args` take precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Required | Path to the VSIX file to publish. | - |
| `auth` | `SEMREL_PLUGIN_AUTH` | Optional | Authentication method: `oidc` (GitHub Actions trusted publishing) or `azure` (Azure credential). | `oidc` |

## Release context used

| Field | Description |
| --- | --- |
| version | Release version; a leading `v` is removed. |
| dry-run | When true, the plugin validates its inputs and reports the command instead of running it. |

## Behavior

Configure the corresponding Marketplace publisher trust and CI identity
beforehand. `VSCE_PAT` is removed from the child process to avoid conflicting
with the selected trusted authentication method.

The release version must be numeric `X.Y.Z`; SemVer prereleases and build
metadata are not supported. Marketplace prereleases use numeric versions and
must be marked when building the VSIX. The embedded package and VSIX manifests
must agree on identity and release version.

In dry-run mode the plugin validates the archive and reports the command
without calling `vsce` or publishing. Actual publishing requires an
appropriately configured Marketplace account. After a successful publish the
`Publish` response lists the VSIX file name in `published`.

Try the plugin manually with `semrel plugin call`:

```bash
semrel plugin call publisher-vscode --phase release --version 1.2.3 \
  --arg file=dist/extension.vsix --dry-run
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-vscode/
