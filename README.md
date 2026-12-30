# FormalSpecGen judge artifacts

Append-only preservation of exact third-party verifier distributions used by FormalSpecGen. Release assets are stored under versioned immutable releases; no `latest` URLs are used by consumers. SHA-256 remains mandatory even when downloading from this mirror.

## Preservation policy

- Never replace a published asset or reuse a release tag.
- Include a machine-readable catalog, SHA256SUMS, original license notices, upstream source references and corresponding source archives where required.
- Preserve upstream binary archives byte-for-byte. This repository does not assert that a preserved judge is current, secure, or qualified for every workflow.
- Qualification belongs to the consuming FormalSpecGen revision, toolchain and acceptance evidence, not this mirror.
- Preserve an independent offline copy. GitHub release immutability prevents ordinary asset replacement; it does not guarantee perpetual hosting.

## Preserved baseline

`prusti-2024-03-26-1504` preserves the qualified legacy Prusti archive, whose original nightly release was removed upstream. Its unchanged binary archive has SHA-256 `1f504aa6b26169e8438c9e98624f800c20a6193a997df19768b28d8173b35057`.

Prusti and the included Viper components are distributed under MPL-2.0 with the exceptions in their original license notices. Their exact sources are release assets; the Prusti source bundle also contains its locked Rust dependency sources and their notices. The unchanged upstream archive retains Z3/Boogie notices and the Viper server JAR's third-party notices. The separate notices archive makes those notices easy to inspect. No endorsement by the upstream projects is implied.

Other judges will be added only with their own source/license review and explicit immutable catalogs. This repository's metadata does not relicense third-party release assets.

## Preserved upgrade candidate

`prusti-2026-11-27-1309` preserves the upstream Prusti 0.3.0 nightly, requiring `nightly-2026-08-15`. Its archive is unmodified and its source bundle includes the exact PCG submodule, locked Rust dependencies and matching Viper component sources. Preservation does not establish exact-revision FormalSpecGen qualification. The previous qualified baseline remains available separately.
