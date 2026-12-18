# AGENTS.md — warpdotgreen/monitoring

Guidance for coding agents. Everything here was checked against the code; if you change behavior described below, update this file in the same PR.

## What this is

Uptime monitor for [warp.green](https://warp.green) bridge validators (Chia <-> EVM). Two unrelated parts live here:

1. **Validator status service** (`src/`, TypeScript, Node). Opens one WebSocket per validator to that validator's own Nostr relay, records which validators posted a signature for each bridge message, and serves an HTTP API that external monitors (BetterStack, Prometheus/Alertmanager, status pages) poll. It is the "outside view" of a validator: is its relay reachable, and did it sign the latest message that its peers signed.
2. **Height heartbeat scripts** (`monitor-chia.sh`, `monitor-eth.sh`). Standalone bash loops a validator operator runs next to their own nodes; they push a ping to a monitoring URL whenever the node's block height changes. Nothing in `src/` uses them.

It does not follow either blockchain, holds no keys, and signs nothing. It only compares validators against each other, so it **cannot detect all validators failing at once** or a bridge with no traffic.

## Commands (verified)

| Purpose | Command | Notes |
| --- | --- | --- |
| Install | `npm ci` | Works on Node 20.19. **Fails on Node 26** (`sqlite3@5.1.7` has no prebuilt binary and `node-gyp` rebuild fails). The Docker image uses `node:18`. Use Node 20 locally (`.nvmrc`); PR CI uses the same. |
| Build | `npm run build` | `tsc` -> `dist/`. This is the only static check. |
| Run | `npm start` | `node dist/index.js`. Connects to the real relays in `config.json` (read-only subscriptions) and listens on `localhost:3030`. |
| Test | none | There is no test script, test framework, or test file. |
| Lint/format | none | No ESLint/Prettier config. `tsconfig.json` has `"strict": false`. |
| Docker | `docker build . -t monitoring` | Not run locally while writing this doc; CI runs it on every push to `main`. |

Safe local smoke test (does not touch a real DB or the default port):

```bash
npm run build && DB_PATH=/tmp/events-test.db PORT=3939 npm start
curl -s localhost:3939/status
```

`ts-node` is a devDependency but no script uses it.

## Layout

| File | Role |
| --- | --- |
| `src/index.ts` | Loads config, calls `addConnection` for every validator, defines the Hono routes, starts the server. |
| `src/connections.ts` | `addConnection(validator)`: WebSocket to the relay, `REQ` subscription, ping/pong keepalive, reconnect, event filtering, calls `addEvent`. `isValidEvent(event, pubkey)` recomputes the NIP-01 event id (sha256 of `[0, pubkey, created_at, kind, tags, content]`), requires it to equal `event.id`, then awaits `schnorr.verify` against the configured pubkey; it returns `false` and never throws on malformed input. `isRelayConnected(relay)` reads the in-memory `connectedRelays` map. |
| `src/events.ts` | SQLite (`events` table: `rc` PK, `created_at`, `pubkeys` JSON array). `addEvent` upserts; `isPubkeyParticipating(pubkey)` is the liveness rule. |
| `src/types.ts` | `Validator`, `SignedEvent`, `StoredEvent`. |
| `config.json` / `config.testnet.json` | Validator list (`pubkey` = Nostr pubkey hex, `relay` = wss URL) for mainnet / testnet. |
| `monitor-chia.sh`, `monitor-eth.sh` | Height heartbeat scripts (see below). |
| `Dockerfile`, `.github/workflows/build.yml` | Image build and publish. |

### HTTP API (consumed by external monitors — treat as a public contract)

| Route | Behavior |
| --- | --- |
| `GET /check/:pubkey` | `204` healthy; `500` + `{"error": ...}` when relay is disconnected or the pubkey is not participating; `400` `{"error":"Unknown Pubkey"}` if not in config. |
| `GET /metrics/:pubkey` | Always `200`, Prometheus text with a single gauge `validator_status` (`1`/`0`). An **unknown pubkey returns `0`**, not an error. |
| `GET /status` | Always `200`, JSON map `pubkey -> "OK" | "Relay is not connected" | "Pubkey does not participate in signing"`. |

The README documents all three routes, the env vars, and two alert rules: `validator_status == 0`, and `absent(validator_status)` / `up == 0` for when the service itself can't be scraped. Keep it in sync with any route or env change.

### Liveness rule (`isPubkeyParticipating` in `src/events.ts`)

A validator is "participating" iff its pubkey is in the `pubkeys` list of the **single newest** row that is at least 60 seconds old **and** has at least 4 signers. Consequences:

- The `60` (propagation grace) and `4` (minimum signers) are hardcoded in the SQL. Keep the comment above the function in sync if you change them.
- No qualifying row (fresh/empty DB and fewer than 4 validators signed anything in the last 24h) -> everyone is reported as not participating.
- The verdict only changes when a new bridge message gets 4+ signatures. With no bridge traffic, the last verdict stands indefinitely (a validator that died after the last message still shows OK as long as its relay is up; one that missed the last message stays red until the next).
- `created_at` is taken from the Nostr event (validator-supplied clock); on conflict the earliest value is kept.

## Cross-repo interfaces

- **`cli` (validator software)** publishes signatures in `cli/commands/followers/sig.py` as Nostr kind-1 notes with tags `["r", route_data]`, `["c", coin_data]` in that order. `src/connections.ts` identifies bridge signatures **positionally** (`tags[0][0] === "r" && tags[1][0] === "c"`) and uses `rc = tags[0][1] + tags[1][1]` as the message key. `coin_data` is an empty string for non-Chia destinations but the tag is still present. Validator control notes ("stop ..."/"start ...", no tags) are kind 1 too and are skipped by this check. Format reference: `docs/developers/warp.green/collecting-signatures.md`. If the tag order/shape changes in `cli`, this service silently stores nothing and every validator goes red.
- **`cli/commands/monitoring.py`** is a Python port of `monitor-chia.sh` / `monitor-eth.sh` and its docstring says it matches them (120s / 60s interval, `GET {url}?status=up&ping=&msg={height}`, ping only when height changes). Changing the scripts' interval or URL format means changing that file too.
- `warp-ui` and `cli` read the same relays for the same kind-1 events, but do not call this service.
- The validator lists here are maintained by hand; nothing syncs them with the on-chain validator set or with other repos' configs.

## Config and environments

Env vars (all optional): `CONFIG` (default `../config.json`), `DB_PATH` (default `./events.db`), `PORT` (default `3030`), `HOST` (default `localhost`), `AGENT` (WebSocket `User-Agent`, default `validator monitoring`).

- `CONFIG` is passed to `require()`, so a relative path resolves **relative to `dist/`**, not the working directory. `DB_PATH` is relative to the working directory.
- **Mainnet vs testnet is only the config file.** One process monitors one network. `config.json` is mainnet; for testnet, point `CONFIG` at the testnet file or mount it over `/app/config.json`.
- The Docker image does **not** contain a config file (the `Dockerfile` copies only `package*.json`, `tsconfig.json`, `src/`). It must be mounted at `/app/config.json` or the process fails at startup. `events.db` must also be mounted (create it with `touch` first) or history is lost on restart. `HOST=0.0.0.0` is required in a container.
- There are no secrets in this repo and the service needs none. The heartbeat scripts contain placeholder monitoring URLs (`[paste-your-...-URL-here]`); real push URLs are credentials — never commit one.

## Deploy / CI

- `.github/workflows/build.yml` runs **only on push to `main` and on release creation**. It builds a multi-arch (`linux/amd64,linux/arm64`) image and pushes `ghcr.io/warpdotgreen/monitoring` with tags: branch name (`main`), `sha-<short>`, and the version for `v*` tags.
- `.github/workflows/pr-check.yml` runs on every pull request: `npm ci`, `npm run build` (the only type check), and a config check that both config files have 64-hex pubkeys, `wss://` relays, and no duplicate pubkeys or relays. There are still no tests.
- Merging to `main` immediately republishes `:main`, which operators pull. There is no staging step. Hosting of the public instance is not defined in this repo.

## Known hazards (verified; do not make them worse, fix deliberately)

1. **Unrecognised events are dropped silently.** Processing errors in the message handler are now logged (`could not process message: ...`), but a well-formed event whose tags don't match the positional `r`/`c` check is simply ignored, so a tag-format change in `cli` still looks like "no events".
2. **`/metrics` hides errors as `0` and outages as nothing.** The README alert `validator_status == 0` does not fire when this service is down or the scrape fails (no sample), only when it answers `0`.
3. **`isRelayConnected` is keyed by relay URL**, so two validators sharing a relay URL share connection state. The subscription asks for `limit: 500` events per author and drops anything older than 24h.
4. **`events.db` is never pruned.**
5. **Heartbeat scripts ping only on height change** and ignore the ping's HTTP result; `monitor-eth.sh` treats height `0`/unparseable as failure. They report "node is advancing", not "node is synced" or "validator is signing".

## Conventions

- TypeScript, CommonJS output, 2-space indent, double quotes, semicolons. No formatter is enforced; match the surrounding file.
- Logging is plain `console.log`/`console.error`; per-relay logs are prefixed with the relay URL via the local `log` helper.
- Config is loaded with `require()` at startup and never reloaded; a config change needs a restart.
- Commit messages are short, lowercase, imperative, no prefix convention (`min threshold 4`, `remove Goby monitoring`). Work lands on `main` through small PRs.
- Adding/removing a validator is a one-entry edit to `config.json` and/or `config.testnet.json`; keep mainnet and testnet entries in the right file (relay hostnames usually make the network obvious).

## Do not

- Do not change route paths, status codes, the `validator_status` metric name, or the error strings without treating it as a breaking change for external monitors and updating `README.md`.
- Do not count an event before `await isValidEvent(...)` returns `true`, and keep that function non-throwing. Unverified events would let anyone who can write to a relay make a validator look healthy, and an unhandled rejection in the `ws.on("message")` handler crashes the process (that was the bug fixed in #8).
- Do not loosen the liveness rule (signer threshold, 60s age, 24h cutoff, tag matching) or add fallbacks that return healthy on error. When in doubt, fail red.
- Do not change the heartbeat scripts' interval or ping URL format without the matching change in `cli/commands/monitoring.py`.
- Do not commit `events.db`, `dist/`, real monitoring push URLs, or a testnet config as `config.json`.
- Do not bump `sqlite3` or the Node base image without rebuilding the Docker image for both architectures.
- Do not add a `/metrics` or `/status` branch that reports a validator absent from the config as healthy.
