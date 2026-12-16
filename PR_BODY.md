Adds a **manual-only** live canary that dogfoods a Strands Factory deployment end to end, plus a hermetic regression test that proves the workflow before it ever runs live.

```
workflow_dispatch on main → GitHub OIDC → Actions ingress → agent runtime → model → sandbox
→ clone this repo at the dispatched commit → py_compile → sha256(nonce + invoke.py) → poll → verify
```

## Why a challenge digest, not a pass marker

- The poll `result` is every turn's text joined, so an exact-match check fails on narration. The workflow extracts the last `FACTORY_DOGFOOD <64 hex>` line instead.
- A marker written in the prompt can be echoed without running anything. Here the runner generates a random nonce, and the agent must return `sha256(nonce + "\n" + strands-factory/action/invoke.py)` at the dispatched commit. The runner computes the expected digest only after the run ends, so it is never visible to the agent.
- `action/invoke.py` exits 0 on a poll timeout. The verify step requires `status == completed`, so a run still going at the timeout fails.

## Changes

| File | Change |
|---|---|
| `.github/workflows/strands-factory-dogfood.yml` | New: `workflow_dispatch` only, `permissions: {}` with the job limited to `contents: read` + `id-token: write`, pinned checkout without persisted credentials, one session per run attempt, `cancel-in-progress: false` (cancelling the job does not stop the remote run), 1200 s Action timeout inside a 30 min job |
| `strands-factory/tests/action/test_dogfood_workflow.py` | New hermetic test (52 tests), described below |
| `.github/workflows/strands-factory.yml` | Path filters include the dogfood workflow, so its test runs whenever it changes |

No runtime, IAM, infrastructure or dependency changes.

## Testing

`test_dogfood_workflow.py` runs the **real `action/invoke.py`** against a stand-in deployment whose "sandbox" executes the prompt's own shell command against a local git repository. It also runs the workflow's own challenge and verification scripts under both shells GitHub uses (`bash -e`, `bash -eo pipefail`). It covers:

- **Shape:** manual trigger only, least privilege, pinned actions, no `${{ }}` in shell, a session per attempt, job timeout above the Action timeout.
- **Policy:** the ingress allow-list documented in the workflow header admits this workflow from `main`. It denies other branches, other workflows, forks, the wrong audience and `pull_request_target`.
- **Passes:** an honest run, and a later correct line after an earlier wrong one.
- **Fails:**
  - a reply with no digest
  - the echoed `<digest>` placeholder
  - a nonce-only, file-only or other-commit digest
  - 65 hex characters, or an uppercase digest
  - a commit that doesn't exist
  - a file that doesn't compile (stops before the digest)
  - a run still going at the timeout
  - `failed` or `cancelled` runs
  - an Action error
- **Re-runs:** a re-run gets a new nonce and its own session.

Results (run in a sandbox that could not install the full locked environment, so `--noconftest` with a local YAML parser):

- 160 passed on Python 3.10, 3.11 and 3.12 (the new tests plus the existing `tests/action` and `test_actions_ingress.py` suites).
- `ruff check` (0.17.6) is clean.
- A mutation check broke the workflow 18 ways and the tests caught all 18. Examples: dropping the status check, disabling the digest comparison, hashing without the nonce, checking out `main` instead of the SHA, adding a cron, granting write permission, a per-run session, an Action timeout above the job's, removing the path filter.

This PR's CI is the first full-suite run with `tests/conftest.py` active.

## Before the first dispatch (deployment, not this PR)

```
actions_repositories=strands-agents/devtools
actions_workflows=strands-agents/devtools/.github/workflows/strands-factory-dogfood.yml
actions_default_branch=main
actions_audience=strandly
```

Also set the repository variable `STRANDS_FACTORY_API_URL` to the Dashboard stack's `ApiURL` output. For the first runs, prefer a deployment without GitHub write access to this repository.

## Known limits

- A live run is only possible after merge: dispatch needs the file on `main`, and the ingress rejects other refs.
- The digest is strong evidence, not attestation. The Actions route can't restrict the agent's tools, and the prompt is the only guard keeping it read-only. The prompt is static and its only inputs are the SHA and a hex nonce.
- Each dispatch costs one model run plus one cold sandbox session (an EC2 instance and an EBS volume kept up to 5 days).

## Follow-ups (separate PRs)

1. Add a daily schedule after 3 consecutive manual passes, with a named owner and alert route.
2. `action/invoke.py`: retry dropped connections (`URLError`/timeouts are not caught today, so one network blip during polling fails the canary), and stop printing agent-controlled text as an `::error::` workflow command.
3. Trusted tool-execution evidence, for real sandbox attestation.
4. A mutation canary on a disposable repository: branch, push, draft PR, cleanup.
