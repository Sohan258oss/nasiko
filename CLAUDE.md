# CLAUDE.md

Project rules for AI agents working in this checkout. The binding standards are
[`docs/CLEAN_CODE_GUIDE.md`](docs/CLEAN_CODE_GUIDE.md) and [`CONTRIBUTING.md`](CONTRIBUTING.md);
this file adds what is specific to our work.

## Goal

Extend replay evals ([`docs/EVALS.md`](docs/EVALS.md), crate `evals/`) beyond Rust/Cargo so more
teams can learn which cheaper model is good enough for their work, and what it costs, from real
numbers. Our direction is **Python (pytest)**: detect build and test commands, split test files
from the fix, parse pytest results per test, and gate and grade correctly. Stretch goal: JS/TS
(vitest, jest).

Pipeline: Harvest → Rewrite → Gate (FAIL_TO_PASS / PASS_TO_PASS over repeated runs, flaky tests
dropped) → Screen → Replay (opencode in a sandbox, network = LLM Router only) → Grade (fresh
container with no network; resolved only if every hidden test passes; cost is the router's figure).

## Hard rules

1. **Every model call goes through the Nasiko LLM Router.** Never call a provider directly.
2. **Hidden tests never leak** into anything the replay agent sees: issue text, repo snapshot,
   prompts or environment.
3. **No secrets:** never commit API keys, `.env` files or private session data, not even in
   fixtures or tests.
4. **Git authorship is the user's alone.** Never add `Co-Authored-By`, "Generated with Claude"
   or any AI attribution to commits or PRs, and never add Claude as a collaborator.
5. **Small, reviewable changes** that follow the surrounding code. Extend existing trait seams.
   No unrelated refactors, and no new dependencies without a stated reason (declare them once in
   the root `Cargo.toml`).
6. **Grading must be ungameable:** handle flaky tests, report honest error bars, and treat bad
   input as an `Err`, never a panic.

## Before calling a change done

All must pass with **zero warnings**. Report the actual results:

```sh
cargo fmt --all --check
cargo check --workspace
cargo clippy --workspace --all-targets -- -D warnings
just test-unit
```

New behaviour needs hermetic unit tests (no network, DB or Docker). Update docs when behaviour
changes, and keep everything runnable from the README.

## Environment

The dev machine runs Windows. Use PowerShell or Git Bash, and Docker Desktop (WSL2) for sandboxes.
Watch for CRLF issues in shell scripts and test fixtures.
