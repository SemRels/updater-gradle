# updater-gradle

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-gradle?label=version&color=blue)](https://github.com/SemRels/updater-gradle/releases/latest)
[![CI](https://github.com/SemRels/updater-gradle/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-gradle/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-gradle)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-gradle/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-gradle)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-gradle)](https://api.reuse.software/info/github.com/SemRels/updater-gradle)

Updates a Gradle version property.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-gradle`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-gradle
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-gradle/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-gradle:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-gradle:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-gradle/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-gradle"
    phase: pre-tag
    args:
      file: "gradle.properties"
      key: "version"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Optional | Path to `gradle.properties` or a Gradle build file. | build.gradle |
| `key` | `SEMREL_PLUGIN_KEY` | Optional | Property key that stores the version in `gradle.properties`. | version |
| `snapshot` | `SEMREL_PLUGIN_SNAPSHOT` | Optional | When `true`, append `-SNAPSHOT` unless already present. | false |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

In `gradle.properties`, the configured key must occur exactly once. In
`build.gradle` and `build.gradle.kts`, the plugin updates literal
`version = "..."` assignments at project level or directly inside `allprojects`
and `subprojects`; nested dependency and publication versions are untouched.
Dynamic version expressions, unsupported slash expressions, and missing project
declarations cause an error. For other build-script layouts, use a shared
`gradle.properties` or an explicit replacement rule. Only the selected file is
changed.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-gradle/
