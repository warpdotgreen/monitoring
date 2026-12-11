# Known issues

> **Temporary file.** GitHub issues are currently disabled on this repo. Once they're enabled, each item below will be filed as its own issue and this file will be deleted.

Found on 2026-12-10 while writing `AGENTS.md` and the `/review` skill (#6). "Verified" notes say how each item was confirmed.

## 1. Signature verification is a no-op, and a malformed signature can crash the service

`src/connections.ts:67` calls `schnorr.verify(...)` without `await`. In `noble-secp256k1@1.2.14` that returns a Promise, which is always truthy, so `!schnorr.verify(...)` is always `false` and the "invalid signature" branch never runs. Any event with a validator's `pubkey` is counted, whatever its signature.

- Even if awaited, the check only verifies `sig` against the claimed `id`. It doesn't recompute the event id from the event content, so a valid signature could be replayed with different tags.
- For a structurally invalid `sig`, the Promise rejects outside the `try/catch`. Node 20 exits on unhandled rejections.

**Verified:** code read; the unhandled-rejection exit was reproduced by calling the library on its own, not through the running service.

**Fix:** `await` the verify (making the handler async and catching rejections), and recompute the NIP-01 event id from the serialized event before verifying.

## 2. No CI on pull requests, no tests

`.github/workflows/build.yml` runs only on push to `main` and on release, and immediately republishes `ghcr.io/warpdotgreen/monitoring:main`. There's no test script, no test files, and no lint config, so nothing gates a merge.

**Fix:** add a PR workflow that runs at least `npm ci && npm run build`, plus tests for the liveness logic and the signature check.

## 3. Liveness verdicts can go stale

A validator counts as "participating" only if it signed the single newest event that is at least 60 seconds old and has at least 4 signers.

- With no bridge traffic, the last verdict stands indefinitely.
- With an empty database, every validator reports red.
- The threshold of 4 is hardcoded, and the comment above it still says 3.

**Fix:** make the threshold configurable (or derive it from config), fix the comment, and handle the no-recent-traffic and empty-DB cases explicitly, e.g. with an "unknown" state.

## 4. The README's suggested alert misses outages

The README alert rule `validator_status == 0` doesn't fire when the monitoring service itself is down or the scrape fails. `/metrics/:pubkey` also returns `0` with HTTP 200 for an unknown pubkey.

**Fix:** add `up == 0` / `absent(validator_status)` to the documented alert rules, and return 404 for unknown pubkeys.

## 5. Tag matching is positional, and parse errors are swallowed

The service expects `tags[0]` to be `r` and `tags[1]` to be `c`, as published by `cli/commands/followers/sig.py`. If that order ever changes, every validator silently turns red, because parse errors are swallowed by an empty `catch`.

**Fix:** look tags up by name instead of position, and log parse failures.

## 6. `npm ci` fails on Node 26

`sqlite3@5.1.7` has no prebuilt binary for Node 26, and the `node-gyp` rebuild fails. It works on Node 20.19.

**Fix:** add `engines` and `.nvmrc` pinning Node 20 (matching the Dockerfile), or upgrade `sqlite3`.

## 7. Configuration and endpoints are undocumented

- The README doesn't document the `/status` endpoint or the `CONFIG`, `DB_PATH` and `PORT` env vars.
- `CONFIG` resolves relative to `dist/`, not the working directory.
- The Docker image ships without a config; `/app/config.json` must be mounted.

## 8. `events.db` is never pruned

Events older than 24h are ignored on ingest, but stored rows are never deleted, so the database grows without bound.

## 9. Testnet config lists a removed relay

`config.testnet.json` still lists the Goby relay that was removed from mainnet `config.json` in June.

## 10. Dependabot alerts

GitHub reports 102 open Dependabot alerts on the default branch (1 critical, 42 high).

## 11. Heartbeat scripts are duplicated in cli

`cli/commands/monitoring.py` is a Python port of `monitor-chia.sh` / `monitor-eth.sh`. Changes to intervals or ping URLs must be made in both places.

## Unconfirmed observation

During a 12-second local smoke test, `warpgreen-mainnet-relay.midl.dev` showed "Relay is not connected" and the `232220.xyz` validator showed "not participating". This may just have been connection or backfill time; not investigated.
