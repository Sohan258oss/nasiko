# Handoff: Python support for replay evals

Not for the PR. This branch (`wip/handoff`) = `feat/evals-python-support` + this file + `CLAUDE.md`
(the project rules for Claude Code; copy it to the repo root on the new machine).

Fork: https://github.com/Sohan258oss/nasiko (upstream: https://github.com/Nasiko-Labs/nasiko)

## Branches on the fork

| Branch | What | State |
|---|---|---|
| `feat/evals-python-support` | The hackathon work (3 commits on `main`) | Tests and clippy green on Linux |
| `fix/cli-windows-atomic-write` | Windows bug in `nasiko agents import` / session reporting | Separate small PR; 1 commit |
| `wip/handoff` | This file and `CLAUDE.md` | Never merge |

Commits on `feat/evals-python-support`:
1. `bc13e006` language seam (`evals/src/lang/`) + Python project detection
2. `0a6f2f76` Python patch split (`no_tests` / `no_fix` / `binary_without_content`), rename-safe
   test classification, agent never sees hidden test paths
3. `dd7e08f2` pytest results (JUnit + `-rA` fallback, real fixtures), gate/grading/image for Python

Plan with all steps: `docs/plans/python-support.md`. Done: steps 1-8 (except the statement leak
check, step 10). **Next:** step 9, `nasiko eval local harvest-commits --repo <path>` (tasks from a
public repo's commits without Claude Code sessions), then step 11: harvest ~30 commits of a pure
Python repo (attrs / click / marshmallow / more-itertools; check tests run offline), gate, screen,
run 2 priced models through the router, report. Stretch: JS/TS (step 12).

## Setting up the new machine

1. `git clone https://github.com/Sohan258oss/nasiko.git && cd nasiko`
   On Windows first: `git config --global core.autocrlf input` (CRLF breaks `include_str!` of the
   opencode Dockerfile and shell scripts run in containers).
2. `git checkout feat/evals-python-support`, then `git show origin/wip/handoff:CLAUDE.md > CLAUDE.md`
   and add `CLAUDE.md` to `.git/info/exclude`.
3. Toolchain: Rust stable (rustup), `just`, `protoc`, Docker. `cp .env.example .env`, generate
   `SECRETS_ENCRYPTION_KEY` (`openssl rand -base64 32`, must be base64 of 32 bytes),
   `JWT_SECRET` and `AGENT_JWT_SECRET` (separate values), set `EVAL_ENABLED=true`,
   `EVAL_ROUTER_URL=http://server:8080`, a new `ADMIN_PASSWORD`. `.env` is never committed.
4. `docker compose up -d --build` (first build ~20 min).
5. LLM: an OpenRouter (or OpenAI/Anthropic) key in Settings -> LLM router, two priced configs.
   An NVIDIA key will not work for evals: the router's price book (Portkey) has no NVIDIA prices,
   so the preflight refuses unpriced models.

## Gotchas found so far

- **Never commit `Cargo.lock`.** The upstream one is incomplete (691 of 983 packages), so every
  build rewrites it. Stage files explicitly.
- `nasiko-server` does **not compile on Windows** (`harness-shim` uses Unix-only APIs). Check it on
  Linux, e.g. in Docker from the repo root:
  `docker run --rm -v "$PWD:/w" -v nasiko-cargo-registry:/usr/local/cargo/registry -v nasiko-linux-target:/target -e CARGO_TARGET_DIR=/target -w /w rust:latest bash -c "apt-get update -qq && apt-get install -y -qq protobuf-compiler libprotobuf-dev && rustup component add clippy && cargo clippy -p nasiko-evals -p nasiko --all-targets -- -D warnings && cargo test -p nasiko-evals -p nasiko-server --lib evals"`
- Pre-existing upstream warnings, not ours: `nasiko-server` clippy has 9 errors in
  `server/src/error_reporting/mod.rs` (deprecated sentry API, from the stale lockfile) and
  `server/src/observability/service.rs:4079`; the CLI has an unused `Stdio` import on Windows and
  an unused `indicatif` dependency. Clippy with `-D warnings` is clean for `nasiko-evals` and the CLI.
- A FortiGate firewall on the venue Wi-Fi (One97Guest) intercepts Docker Hub's CDN
  (`x509: unknown authority`). Use a hotspot for image pulls, or the `mirror.gcr.io` registry mirror.
- The Rust agent prompt still shows `--test <name>` for integration tests (an upstream leak of a
  hidden target's name); noted for a separate PR, unchanged so Rust results stay comparable.
- Commit as yourself; no AI attribution lines (see `CLAUDE.md`).
