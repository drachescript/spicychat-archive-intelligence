# SpicyChat Archive — Intelligence Mirror

Copy-only distribution of eligible public-data-derived recommendation indexes for QoL and other DragonScript consumers. The [Archive](https://github.com/drachescript/spicychat-archive) remains authoritative. Personal preference learning, ratings/reviews, history and ranking stay local in QoL.

## Status

Initialized. Candidate indexes are not available until a reviewed release has been published.

Each release will have a versioned `manifest.json`, `candidates.json.gz` and 64 bounded facet shards named `00.json.gz` … `3f.json.gz`. Discover all/official-tag/controlled-theme samples using the existing Archive FNV-1a facet hashing contract. Pools are relevant, recent and lesser-known, capped at 150 IDs per pool. Recent is native publication or creation, not observed time or message activity. Classification evidence is not a confirmed native tag.

Verify SHA-256 and byte counts against the manifest; cache immutable assets by release tag and digest. Coverage is partial. Verify live public visibility with native/Archive API before displaying candidates. No free-text keywords, creator names, private content, personal data or telemetry are included in the pilot.

Companion: [Archive Data](https://github.com/drachescript/spicychat-archive-data). Both manifests must match snapshot ID and source manifest digest before combining metadata and indexes.

See [source contract](https://github.com/drachescript/spicychat-archive/blob/main/docs/qol-data-mirror.md). No redistribution license for third-party creator content is implied.
