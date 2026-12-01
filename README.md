# OpenSpec PR gate

GitHub Actions check that refuses to merge a pull request while an OpenSpec
change is still open. All logic lives in a single workflow file — no helper
scripts, no `jq`, no Node.js on the runner.

## What it enforces

An OpenSpec change is **closed** when:

1. it is no longer active — it lives under `openspec/changes/archive/`;
2. every task in its `tasks.md` is checked.

The gate fails when:

- `openspec/changes/` contains at least one active change, even if all of its
  tasks are already checked (the change was not archived);
- an archived change still has an unchecked task (for example it was moved to
  `archive/` manually or archived with `--no-validate`).

The gate does **not** validate the contents of specs, proposals, or deltas. A
commented-out step in the workflow enables that:

```bash
openspec validate --specs --strict --no-interactive
```

`openspec validate --all` covers active changes and specs, but **not** archived
changes, so it cannot replace `--archived`.

## Files

| File | Purpose |
| --- | --- |
| `.github/workflows/openspec-ci.yml` | The whole gate: installs the pinned CLI and runs the checks |
| `openspec/` | Minimal OpenSpec root so this repository can run the gate |

## How it works

1. The workflow installs OpenSpec **2.2.0** as a standalone binary into
   `$RUNNER_TOOL_CACHE/openspec/<version>` (fallback:
   `~/.local/share/openspec/<version>`). The install is skipped when the pinned
   version is already cached. Node.js and npm are not required.
2. `openspec list --json` is parsed with a Python one-liner; the number of
   active changes must be zero.
3. `openspec validate --archived --no-interactive` is the CLI's built-in check
   that every archived change has all tasks checked.

`openspec validate --archived` checks the whole archive, not only the changes
touched by the PR; this is deliberate.

## Runner requirements

The workflow targets a self-hosted Linux x64 runner:

```yaml
runs-on: [self-hosted, linux, x64]
```

Change those labels if the target repository uses a different runner. The host
needs:

- `python3` (for the JSON one-liner);
- `curl` or `wget` (to download the standalone OpenSpec CLI);
- network access to `openspec.dev` and `github.com` (release download);
- a persistent `RUNNER_TOOL_CACHE` (recommended) so the pinned CLI is downloaded
  once and reused by later jobs.

The version is pinned in `OPENSPEC_VERSION`; change it deliberately. If the
runner is Windows, use the PowerShell installer from
`https://openspec.dev/cli/install.ps1` in a `shell: pwsh` step instead; the rest
of the workflow is bash and must be ported as well.

## Runner bootstrap (tested on Ubuntu, Linux x64)

This is the sequence used to register the test runner. The registration token
comes from **Settings → Actions → Runners → New self-hosted runner** and is
valid for about an hour. Do not commit it or paste it into logs.

1. Download the runner package on a machine with a fast GitHub connection. The
   VPS pulled from GitHub at ~200 KB/s; a local download plus `scp` was much
   faster.

   ```bash
   version=2.338.2
   curl -fL -o actions-runner-linux-x64-$version.tar.gz \
     https://github.com/actions/runner/releases/download/v$version/actions-runner-linux-x64-$version.tar.gz
   echo "baebf204307bac6193480852732f0aba2ae97b6c5597c244f4d5558390147c40  actions-runner-linux-x64-$version.tar.gz" |
     sha256sum -c -
   scp actions-runner-linux-x64-$version.tar.gz srv:/opt/
   ```

2. On the server, as root:

   ```bash
   version=2.338.2
   install -d /opt/actions-runner-test-ci
   tar -xzf /opt/actions-runner-linux-x64-$version.tar.gz -C /opt/actions-runner-test-ci
   id -u github-runner >/dev/null 2>&1 || useradd --create-home --shell /bin/bash github-runner
   chown -R github-runner:github-runner /opt/actions-runner-test-ci
   ```

3. Register the runner. Strip whitespace from the token: PowerShell pipelines
   can add a trailing `\r`, and `config.sh` then fails with
   `New-line characters are not allowed in header values`.

   ```bash
   read -r -s TOKEN   # paste the token, press Enter
   TOKEN=$(printf '%s' "$TOKEN" | tr -d '[:space:]')
   su -s /bin/bash github-runner -c \
     "cd /opt/actions-runner-test-ci && ./config.sh \
        --url https://github.com/<owner>/<repo> \
        --token '$TOKEN' \
        --name <runner-name> --unattended --replace"
   unset TOKEN
   ```

4. Install it as a systemd service under the unprivileged user:

   ```bash
   cd /opt/actions-runner-test-ci
   ./svc.sh install github-runner
   ./svc.sh start
   ./svc.sh status
   journalctl -u actions.runner.<owner>-<repo>.<runner-name> -n 20 --no-pager
   ```

   Wait for `Listening for Jobs` in the log.

5. The first workflow run downloads OpenSpec 2.2.0 into
   `_work/_tool/openspec/2.2.0`: a 40.7 MB archive and a 90 MB binary. Later
   runs reuse the cache, so the job takes only a few seconds.

## Install in another repository

1. Copy the workflow:

   ```bash
   mkdir -p .github/workflows
   cp path/to/test-ci/.github/workflows/openspec-ci.yml .github/workflows/
   ```

2. Adjust `runs-on` to the target runner's labels, the target branch in the
   `pull_request` filter, and `OPENSPEC_VERSION` if needed.

3. Make sure the repository has an OpenSpec root (`openspec/config.yaml` and
   `openspec/changes/archive/`). If it does not, run `openspec init` first.

4. Open a pull request and wait for the **OpenSpec changes closed** job.

5. Only after the job is green, add it as a required status check in branch
   protection. The check name is `OpenSpec changes closed` (the job's `name`,
   not the workflow name).

## Local usage

The same commands can be run manually in the repository:

```bash
# Count active changes (must print 0).
openspec list --json | python3 -c 'import json, sys; print(len(json.load(sys.stdin)["changes"]))'

# Validate archived changes (exit code 1 means incomplete tasks).
openspec validate --archived --no-interactive

# Optional: validate the main specs.
openspec validate --specs --strict --no-interactive
```

On a machine without the CLI, install the pinned standalone version:

```bash
curl -fsSL https://openspec.dev/cli/install.sh |
  env OPENSPEC_VERSION=2.2.0 OPENSPEC_INSTALL_DIR="$HOME/.local/bin" sh
```

## Verification plan

Run these scenarios in the test repository before rolling the gate out:

| Scenario | Expected result |
| --- | --- |
| No changes in `openspec/changes/` and a clean archive | pass |
| Active change with unchecked tasks | fail, names the change |
| Active change with all tasks checked but not archived | fail, names the change |
| Archived change with one unchecked task | fail, points at its `tasks.md` |
| All tasks checked and the change archived | pass |

The scenarios were exercised in `mikhail-bogdan/test-ci` on 2026-12-01:
active 0/2 -> fail, active 2/2 -> fail, archived 1/2 -> fail, archived 2/2 ->
pass. The first run took about 10 minutes because it downloaded OpenSpec; later
runs took under 30 seconds.

After the test repository is green, copy the workflow to the real repository,
repeat one passing and one failing PR, and only then make the check required.

Before enabling the gate on the real repository, check two historical
conditions:

- `main` already has active changes: the gate will fail every PR until they are
  archived;
- old archived changes contain unchecked tasks: the gate checks the whole
  archive, not only the PR.

Fix those once (archive or tick the tasks), or scope the check to the PR diff
before making it required.

## Rollout checklist

- [ ] Copy `.github/workflows/openspec-ci.yml` to the target repository.
- [ ] Adjust `runs-on`, the target branch, and `OPENSPEC_VERSION`.
- [ ] Register the runner with the steps above.
- [ ] Open a test PR with an active change; confirm the check fails.
- [ ] Complete and archive the change; confirm the check passes.
- [ ] Add `OpenSpec changes closed` to required status checks.
- [ ] Close the test PR without merging.

## Design notes and limitations

- **Global rule.** Any active change blocks every PR, not only PRs that touch
  that change. This keeps `main` free of in-flight changes and matches the
  "archive before merge" workflow. If unrelated WIP changes must be allowed,
  the rule has to become diff-based (only changes touched by the PR).
- **Pinned CLI.** Pinning avoids a new OpenSpec release silently changing the
  gate. Upgrade by changing `OPENSPEC_VERSION` in the workflow.
- **No Node.js, no jq.** The standalone CLI plus a Python one-liner keeps the
  runner dependency set small. Python 3 is already required by the target build
  server; if that is not true, install Python or use `jq` (at the cost of one
  more dependency).
- **Fork PRs on a self-hosted runner.** `pull_request` runs code from the PR on
  the runner. Keep GitHub's "require approval for outside collaborators" setting
  enabled, or do not expose a self-hosted runner to untrusted forks.
- **No spec validation by default.** Uncomment the optional step if repository
  specs should be checked as well; it is independent of the change-closure rule.
