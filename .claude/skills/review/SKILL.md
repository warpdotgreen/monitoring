---
name: review
description: Review the current branch of the warp.green validator monitoring repo against main before opening or merging a PR. Use when asked to review a branch, diff, or PR here, or to check whether a change is safe to merge. Walks a repo-specific checklist (alert false negatives, Nostr event format shared with the cli repo, HTTP API contract, mainnet/testnet config, Docker/CI impact).
---

# /review — warpdotgreen/monitoring

Review the current branch's changes against `main`. This repo has no tests, PR CI only builds and checks the config files (`pr-check.yml`), and merging to `main` immediately republishes the `ghcr.io/warpdotgreen/monitoring:main` image that operators run, so this review is the only gate. Read `AGENTS.md` first; it describes the liveness rule, the API contract, and the known hazards this checklist refers to.

## 1. Get the diff

```bash
git fetch origin main
git diff --stat origin/main...HEAD
git diff origin/main...HEAD
git log --oneline origin/main..HEAD
git status --short          # uncommitted work is part of the review; say so if present
```

Read every changed file in full, not just the hunks. `src/` is four small files; read all of them whenever any of them changes, because the liveness verdict depends on `connections.ts` and `events.ts` together.

## 2. Verify what can be verified

There is nothing automated, so run these yourself and report the result:

```bash
npm ci            # Node 18 or 20; fails on Node 26 (sqlite3 native build)
npm run build     # tsc; the only static check
```

If `src/` changed, smoke-test against a throwaway DB and port, then hit all three routes (known pubkey from `config.json`, and an unknown one):

```bash
DB_PATH=/tmp/review-events.db PORT=3939 npm start &
sleep 15
curl -s -w ' [%{http_code}]\n' localhost:3939/status
curl -s -w ' [%{http_code}]\n' localhost:3939/check/<pubkey>
curl -s -w ' [%{http_code}]\n' localhost:3939/check/unknown
curl -s -w ' [%{http_code}]\n' localhost:3939/metrics/<pubkey>
curl -s -w ' [%{http_code}]\n' localhost:3939/metrics/unknown
kill %1
```

This opens read-only subscriptions to the real relays in the config; it writes nothing to any network. If `Dockerfile`, `package*.json`, or `tsconfig.json` changed, run `docker build . -t monitoring-review` as well. State plainly anything you could not run.

## 3. Checklist

Go through every item. For each, either report findings or write an explicit N/A line (see output format). Do not skip an item because the diff "looks unrelated".

### A. Can this change silence an alert (false negative)?

The failure that matters most: a validator is down and this service still says it is fine.

- `isPubkeyParticipating` in `src/events.ts`: any change to the SQL (the `>= 4` signer threshold, the `- 60` second age, `ORDER BY created_at DESC LIMIT 1`, the JSON membership test) changes who is reported healthy. Is the new rule stricter or looser, and is that intended? Is the comment above the function kept in sync with the number in the SQL (it already disagrees: comment says 3, code says 4)?
- Does any new code path resolve to healthy on error, empty result, or timeout? Today "no qualifying row" resolves falsy (red) and a DB error rejects (HTTP 500). Keep it failing red.
- `src/index.ts`: each route checks `isRelayConnected(validator.relay)` **and** `isPubkeyParticipating(pubkey)`. Did a route lose one of the two checks, or did the three routes (`/status`, `/check/:pubkey`, `/metrics/:pubkey`) drift apart in logic? They duplicate the same logic by hand.
- `/metrics/:pubkey` must keep returning `validator_status 0` for an unknown pubkey and for any failure. A change that makes it return `1`, omit the sample, or 4xx changes how the README alert `validator_status == 0` behaves.
- `connectedRelays` in `src/connections.ts`: is it still set to `false` in `reconnect` and only set to `true` on `open`? Is the ping (10s) / pong timeout (5s) / connect timeout (5s) / reconnect delay (5s) still able to detect a half-open socket? A leaked interval or a missed `clearTimeout` can leave a dead relay marked connected.
- Stale verdicts: the verdict only updates when a new message collects 4+ signers. Does the change make stale-green more likely (e.g. widening the 24h cutoff, changing `limit: 500`, changing which `created_at` wins in the `ON CONFLICT` clause of `addEvent`)?

### B. Can this change cause false alarms or take the monitor down?

- Any new un-awaited Promise or throw inside the `async` `ws.on("message")` handler? An unhandled rejection there exits the process. Until #8 the un-awaited `schnorr.verify` did exactly that, and also let every event through.
- Signature verification (`isValidEvent` in `src/connections.ts`): is every counted event still gated on `await isValidEvent(...) === true`? Does the function still recompute the NIP-01 id from `[0, pubkey, created_at, kind, tags, content]`, compare it to `event.id`, verify against the *configured* validator pubkey (not one taken from the event), and return `false` rather than throw? If the diff touches it, confirm real events still verify: the smoke test must still show `event:` log lines and `OK` statuses, and no `invalid event id or signature` lines for live relays. Otherwise every validator goes red.
- The `catch` in the message handler logs `could not process message: <error>` per relay. Does new code make that path fire on normal traffic (log spam), or log raw message contents or anything secret?
- Startup: `require(process.env.CONFIG || "../config.json")` throws if the file is missing or malformed. Is a new required config field given a default, so existing operator-mounted configs still load?
- Does anything new block the event loop or add a per-request cost that scales with `events.db` (which is never pruned)? `/status` already runs one identical query per validator.

### C. Nostr event format (shared with `cli` and `docs`)

- `src/connections.ts` assumes kind-1 events with `tags[0] = ["r", route_data]` and `tags[1] = ["c", coin_data]`, in that order, and keys messages by `rc = tags[0][1] + tags[1][1]`. The producer is `send_signature` in `cli/commands/followers/sig.py`; the spec is `docs/developers/warp.green/collecting-signatures.md`. If the diff touches the `REQ` filter (`kinds`, `authors`, `limit`), the tag check, or how `rc` is built, compare against those two files (sibling checkouts at `../cli`, `../docs` if present) and say whether they still agree.
- Changing how `rc` is built changes the primary key of `events`. Existing `events.db` files then hold rows that never match new events. Is that acknowledged (migration, or an instruction to delete the DB)? Note commit history: coins were removed from and then re-added to the identifier (`82cfa91`, `1e216f7`).
- Any schema change to the `events` table needs to work against an existing DB, since `CREATE TABLE IF NOT EXISTS` will not alter one.

### D. HTTP API contract

External monitors depend on: `/check/:pubkey` -> `204` / `500` + `{"error"}` / `400` unknown; `/metrics/:pubkey` -> `200` with gauge `validator_status`; `/status` -> `200` with a `pubkey -> string` map and the exact strings `OK`, `Relay is not connected`, `Pubkey does not participate in signing`.

- Did a path, status code, metric name, content type, or error string change? If so it is a breaking change: flag as high severity unless the PR says so and `README.md` is updated.
- New routes: do they expose anything beyond the public validator list and status (they should not need to)?

### E. Mainnet vs testnet config

- `config.json` is mainnet, `config.testnet.json` is testnet. For each added/removed/edited entry: is it in the right file, is `pubkey` 64 lowercase hex chars with no `0x`, is `relay` a `wss://` URL, are there duplicate pubkeys or duplicate relay URLs (`isRelayConnected` is keyed by relay URL, so duplicates share state)? PR CI checks the JSON, pubkey/relay format and duplicates, but not which network an entry belongs to.
- Removing a validator stops monitoring it: `/check` turns into `400` and `/metrics` into `0` for that pubkey. Is the removal intentional and stated in the PR?
- The signer threshold (`4` in `src/events.ts`) is not derived from the config. If the validator count changes materially, ask whether the threshold should too.
- If env var names or defaults changed (`CONFIG`, `DB_PATH`, `PORT`, `HOST`, `AGENT`), existing deployments break silently; README and AGENTS.md must be updated. Remember `CONFIG` resolves relative to `dist/`.

### F. Secrets

- This service needs no secrets. Flag any new one.
- `monitor-chia.sh` / `monitor-eth.sh` must keep the placeholder values `[paste-your-Chia-monitoring-URL-here]` / `[paste-your-Ethereum-monitoring-URL-here]`. A real push URL in the diff is a leaked credential: critical.
- No `events.db`, `.env`, or private RPC URL committed. New logging must not print full push URLs.

### G. Heartbeat scripts and RPC failure behavior

Applies when `monitor-chia.sh` or `monitor-eth.sh` change.

- They must only ping when a valid height was read **and** it differs from the previous one. Check the failure branches: RPC down, empty output, non-JSON, `result` missing, height `0`. None of these may send `status=up`.
- The loop must survive every failure (no `set -e`, no exit on a failed `curl`), and must not ping the same height forever.
- `cli/commands/monitoring.py` mirrors these scripts (120s Chia / 60s Ethereum interval, `?status=up&ping=&msg={height}`). If interval, URL format, or the ping condition changed here, the same change is needed there; flag it as a cross-repo follow-up.
- The interval is tied to whatever heartbeat timeout operators configured on their monitoring service. Lengthening it can cause false alarms.

### H. Dependencies

- `sqlite3` is a native module: a version bump or a Node base-image change must still build for `linux/amd64` and `linux/arm64` (CI builds arm64 under QEMU).
- `noble-secp256k1` is pinned to the 1.x API where `schnorr.verify` is async; `isValidEvent` awaits it. A major bump changes the API (and whether it's sync), so re-check `isValidEvent` and its non-throwing contract.
- `hono` / `@hono/node-server` / `ws` bumps: re-run the smoke test; check the `c.body(null, 204)` and `c.json(..., 500)` responses still behave.
- Is `package-lock.json` updated consistently with `package.json` (`npm ci` must succeed)? The Dockerfile uses `npm install`, so a stale lockfile will not fail CI.

### I. Deploy / CI impact

- `.github/workflows/pr-check.yml` runs on PRs (`npm ci`, `npm run build`, config check). Did it pass? `build.yml` runs only on push to `main` and on release. After merge, `:main` is republished and operators pick it up. Would this change break an existing deployment that mounts `/app/config.json` and `/app/events.db` and sets `HOST=0.0.0.0`?
- `Dockerfile` copies only `package*.json`, `tsconfig.json`, and `src/`. A new runtime file outside `src/` (or a new top-level import of one) will be missing from the image.
- Workflow edits: are `permissions` still minimal (`contents: read`, `packages: write`), is `platforms` still both architectures, are tags unchanged (`:main`, `sha-*`, version)? Any new third-party action or `pull_request_target` trigger is high severity.

### J. Tests

- There are none. Do not report "tests pass". For any change to the liveness rule, event parsing, or routes, require evidence in the PR (smoke-test output, or a new test). If the diff adds a test setup, check that `npm test` actually runs it and that it does not need live relays.

### K. Docs

- `README.md` documents the Docker run line, `/check`, `/metrics`, and the Prometheus alert rule. `AGENTS.md` documents the liveness rule, env vars, API table, cross-repo interfaces, and known hazards. If the diff changes any of those, the docs must change in the same PR. If the diff fixes a listed hazard, remove it from `AGENTS.md` and from this checklist.

## 4. Output format

Reply with exactly these sections:

```
## Summary
<2-3 sentences: what the branch does, and a verdict: APPROVE / APPROVE WITH NITS / REQUEST CHANGES>

## Verification
- npm ci: <pass|fail|not run + why>
- npm run build: <pass|fail|not run + why>
- smoke test: <routes hit and status codes | not run + why>
- docker build: <pass|fail|not needed|not run + why>

## Findings
### [CRITICAL|HIGH|MEDIUM|LOW|NIT] <short title>
- Where: <path>:<line>
- Checklist: <letter, e.g. A>
- Problem: <what is wrong and the concrete failure it causes>
- Fix: <specific suggestion>

## Checklist coverage
- A. Alert false negatives: <N finding(s) | considered, N/A — reason>
- B. False alarms / crashes: ...
- C. Nostr event format: ...
- D. HTTP API contract: ...
- E. Mainnet/testnet config: ...
- F. Secrets: ...
- G. Heartbeat scripts / RPC failures: ...
- H. Dependencies: ...
- I. Deploy / CI: ...
- J. Tests: ...
- K. Docs: ...
```

Rules:

- Every finding has a `path:line` that exists in the current checkout.
- Every checklist letter appears under "Checklist coverage", either with a finding count or as `considered, N/A — <one-line reason>`. Never omit a letter.
- Severity: CRITICAL = leaked credential, or a validator outage would go unreported; HIGH = breaks the API contract, the event format match with `cli`, an existing deployment, or crashes the process; MEDIUM = false alarms, stale docs for changed behavior, unverified risky change; LOW/NIT = everything else.
- Report pre-existing problems (see "Known hazards" in `AGENTS.md`) only if the diff touches or worsens them; otherwise leave them out.
- Order findings by severity. If there are none, write "No findings." under Findings and still fill in the coverage list.
- Do not edit files or post comments as part of the review unless asked.
