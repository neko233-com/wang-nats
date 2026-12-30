---
name: wang-nats
description: "Use Core NATS bounded synchronous wire session, publisher flush and subscription identity."
---

<!-- wang-library-agent-skill:v1 -->
# wang-nats

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-nats`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Source revision: `7bd32bc0338b480c67edff11cf746f2135c4c185` (reviewed source, not a release tag).
- Catalog source evidence: `414f0c33058fa53e4d9c4aab2c11d354e839b554` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Nats = { git = "https://github.com/neko233-com/wang-nats", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Nats;`. Do not silently update an existing lock.

## Choose the API

`Connect`, `Publish`, `Subscribe`, `Receive`, `Flush`, `Request`

- One owner per socket; positive monotonic subscription IDs, exact wildcard subject matching and absolute delivery maxima. Dedicated Request uses unique inbox; Flush publisher-only.

## Boundaries

- PING/PONG is preceding connection command processing, not persistence or remote delivery; no real broker/TLS/auth/JetStream acceptance.

## Local validation

- Canonical source migration: CWANG=0 strict ownership check and Mac primary development VM 19/19 actual (compiler b7c9c8a64b3e; pre-release). Historical platform receipts remain separately scoped.

- Start with `wang check .`; run only the affected existing test group(s): `tests/Nats.test.wang`.
- Example from repo root: `wang test tests/Nats.test.wang --strict -j 1` and `wang test tests/Nats.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
