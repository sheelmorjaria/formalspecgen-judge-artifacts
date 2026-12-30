# Asset publication requirements

1. Resolve the exact upstream release/commit and download over HTTPS.
2. Compare the binary archive against the existing qualified lock, or an independently published upstream asset digest for upgrade candidates.
3. Inspect bundle notices and source requirements before publication. Retain notices and the exact corresponding source components with each release.
4. Stage assets and produce SHA256SUMS plus the versioned catalog before upload.
5. Enable immutable releases; upload into a draft release and verify remote asset digests before publishing once.
6. Download from the public mirror into an empty cache, compare hashes, install, and repeat offline.
7. Qualify positive and negative execution separately. Preserving bytes is not verification qualification.

No automatic nightly pruning. No replacement (`--clobber`) operations. No signing or verification keys are published.
