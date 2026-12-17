# Changelog

All notable changes to `ooxml-validate` are recorded here.

Before 1.0 the JSON report shape, the exit codes and the TypeScript types may
change. Every such change appears here, with a version bump — it will not happen
quietly. Pin accordingly if you depend on the report shape.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.6] — 2026-12-17

No change to the report shape, the exit codes or the oracle's behaviour. The
Open XML SDK stays at 3.5.1.

### Changed

- The package is built and published with current development tooling (pnpm
  12.29, oxlint 1.98, oxfmt 0.83, TypeScript types for Node 24.19.5) and current
  CI actions.
- The oracle's test suite runs on xunit.v3 4.0.4.

## [0.0.5] — 2026-11-11

No change to the report shape, the exit codes or the oracle's behaviour.

### Changed

- Documentation and source comments describe the binary resolution order, the
  lock-file enforcement and the CI jobs as they actually are, and refer to
  "consumers" generically.
- The package is built and published with the current CI toolchain (Node 26,
  pnpm 12, actions pinned to commit digests).

## [0.0.4] — 2026-09-29

### Changed

- **Report shape:** every result carries `truncated`, `true` when the
  1000-per-file diagnostic cap dropped some. A file at the cap and a file with
  forty thousand diagnostics used to be indistinguishable, and a capped list
  baselined as complete loses entries on SDK bumps that fixed nothing. The
  diagnostic snapshot gains `"truncated": false` on every entry and nothing else.

### Added

- `OOXML_VALIDATE_TIMEOUT_MS` bounds each oracle invocation (default two
  minutes). A child that runs past it is killed with SIGKILL and the call rejects
  with an error naming the file.
- A package whose zip directory declares more than 512 MiB uncompressed is
  refused without being opened, with a `PackageTooLarge` diagnostic of the new
  type `Limit`. A 2 MB package inflating to 2 GB used to drive the oracle past
  4 GB of RSS.
- The oracle now runs under a 3 GiB managed-heap ceiling, from both the API and
  the `ooxml-validate` command. A package that inflates past what it declares
  fails as a `PackageOpenError` on that one file rather than getting the whole
  process OOM-killed. An existing `DOTNET_GCHeapHardLimit` is respected.

### Fixed

- `oracleVersion()` threw a bare `SyntaxError` when the binary printed something
  that was not JSON. It now names the binary and shows what it printed, and checks
  the `{tool, sdkVersion}` shape. Reports are also checked for string `format` and
  `sdkVersion`, which used to flow out as `undefined` from a wrong binary.
- `validateBuffer(s)` throws a `TypeError` for an `ext` that is not a bare
  extension. It went into the temp filename unchecked, so `'../../x.pptx'` could
  write the caller's bytes outside the temp directory, where cleanup never
  reached them, overwriting whatever was there.
- The `ooxml-validate` command reported every signalled oracle as exit 129
  (SIGHUP). It now exits 128 plus the signal's number, as a shell does, so an
  OOM-killed oracle reads as 137.
- `probeFormats` given the same path twice returned one row with two counts per
  format, so `counts` no longer lined up with `formats`. Repeated paths now
  collapse to one row, and a result for a path that was not submitted is an error
  rather than silently dropped.
- `validateBuffers` no longer deletes its temp files while some of its inputs are
  still queued. When one input failed, its siblings' files used to vanish before
  they were read, failing the batch they shared with other callers and sending
  everyone in it through the slow one-file-per-process retry.
- An oracle process that never exited used to hang its caller and every later
  call in the same Node process, since the queue runs one invocation at a time.
  It is now killed at the time limit, and the queue carries on. The stdout cap
  also kills with SIGKILL now, so a child ignoring SIGTERM cannot outlast it.
- `validate()` rejects a path containing a line break with an error naming it.
  The path list travels one path per line, so such a path used to arrive as two:
  either a failure blamed on a fragment nobody submitted, or two other files
  validated in its place. The other files in the same batch are unaffected.
- When a batch fails and is retried one file per process, those retries now run
  one at a time rather than all at once. The concurrent retry briefly meant 32
  oracles in parallel, and under a hang, 32 children each running out a full
  timeout together.
- A one-file report is matched to its input by path, as batch reports already
  were, rather than by taking its only result. A report naming some other file is
  now an error instead of being handed back as the caller's verdict.
- A downloaded binary is staged beside the cache rather than under the system
  temp directory, so moving it into place is an atomic rename. The copy fallback
  used across filesystems could leave a half-written binary in the cache if
  interrupted.

## [0.0.3] — 2026-08-15

### Fixed

- A bare `--` now ends the options rather than failing with `Unknown option: --`.
  Everything after it is treated as a path, even if it is spelled like a flag.
  Package managers forward the separator when the CLI is run through a script, so
  `pnpm run validate:ooxml -- book.xlsx` — the habitual spelling — used to be the
  one that did not work. The alternative was a wrapper script in every consumer
  repo to shift it off, which is the divergence this package exists to remove.

## [0.0.2] — 2026-08-15

No functional change; the code is identical to 0.0.1.

It exists to exercise the automated release path end to end, which 0.0.1 could
not: npm's trusted publishing needs the package to already exist on the registry
before a publisher can be configured for it, so the first publish had to be a
manual one. This is the first release cut entirely by the workflow — binaries,
checksums, provenance and the npm publish.

## [0.0.1] — 2026-08-15

First release. Deliberately a small version number: the contract is not frozen,
and this exists so the download, checksum and attestation paths get exercised by
a real install rather than by a local link.

### Added

- The .NET oracle: validates `.pptx`, `.xlsx`, `.docx` and their macro-enabled and
  template variants against the Open XML SDK's schema validator, pinned to
  `DocumentFormat.OpenXml` 3.5.1 on `net10.0`.
- Exit codes `0` clean / `1` errors found / `2` could not run, with diagnostics on
  stdout as JSON and tool failures on stderr.
- `--files-from <path|->` for batching without hitting `ARG_MAX`, and `--version`
  reporting both the tool and the Open XML SDK it links.
- The Node package: `validate`, `validateBuffer`, `validateBuffers`,
  `validatorAvailable`, `probeFormats`, `oracleVersion`, `FILE_FORMAT` /
  `FILE_FORMATS`, and the report types.
- Lazy binary resolution with checksum and GitHub build provenance verification,
  a shared cache outside the package directory, and an opt-in source build.
- Batching that holds the process to one validator child at a time.
- An `ooxml-validate` CLI.
