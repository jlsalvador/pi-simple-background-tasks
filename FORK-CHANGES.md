# Fork changes: pi-simple-background-tasks vs pi-background-tasks

This package is a **KISS fork** of
[pi-background-tasks](https://github.com/ismailsaleekh/pi-background-tasks).

## Fork base and comparison versions

- **Fork base**: upstream `v2.6.9`, commit `4aceb55`.
  The first commit of this repo (`990d60a`, "Import pi-background-tasks 2.6.9 as the fork base") is byte-identical to that upstream commit.
- **Upstream at last comparison** (2026-12-05): `v2.6.12`, commit `e9d24fe`.
- **Commits in upstream after the fork base**: 8 — see "Upstream since the fork base" below. None are adopted.

## Divergence summary

Relative to the 2.6.9 source, the fork changes **69 files (34,235 lines removed, 5,275 added)**, ending with **14 source files** plus a 4-file `node:test` platform suite:

| Subsystem (as in 2.6.9)                                                                                                                                      | Fork                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Background-task core: `registry`, `common`, `extension-api`, `durable-fs`, `task-durable`, `shell-policy`, `windows-taskkill`, `ui/background-tasks-manager` | **Kept, simplified**                                      |
| `reload-shell-owner` (lease/nonce handoff protocol for reload survival)                                                                                      | **Removed** — replaced by the detached-spawn design below |
| Fusion workflows (`src/core/fusion/*` + `fusion-extension.ts` + `fusion-child-extension.ts` + `ui/fusion-model-selector.ts`)                                 | **Removed** (~15k lines)                                  |
| Delegate (`src/core/delegate/*` + `delegate-extension.ts` + `delegate-child-extension.ts`)                                                                   | **Removed** (~5k lines)                                   |
| Claude/Anthropic impersonation (`anthropic-attribution*.ts`)                                                                                                 | **Removed** (~3.7k lines)                                 |
| Attested Pi runs (`attested-pi-*.ts`)                                                                                                                        | **Removed** (~1k lines)                                   |
| Context projection & budgeting (`src/core/context/*`)                                                                                                        | **Removed** (~1.6k lines)                                 |
| Pi-agent telemetry (`isAgent` end-to-end)                                                                                                                    | **Removed**                                               |
| Dead EventBus request layer                                                                                                                                  | **Removed**                                               |
| Update check + footer update hint (`update-check.ts`)                                                                                                        | **Removed**                                               |
| TUI footer + seen/unread task state                                                                                                                          | **Removed**                                               |
| `/bg-tasks` alias                                                                                                                                            | **Removed**                                               |
| `pi-launch.ts`, `canonical-json.ts`, `BACKGROUND-TASKS-INSTRUCTIONS.md`                                                                                      | **Removed**                                               |

## What the fork adds / changes

- **Single detached task path, survival without flags** — every task spawns fully detached: on POSIX in its own process group (no pipes, no in-process ownership); on Windows as an outer process created **by the WMI service** (`Win32_Process.Create`), because direct children of the Pi process — no matter how detached — die together with it through job/console-session teardown (reproduced on a real Windows 11 VM with `taskkill /F` on the Pi process; WMI-created processes survive it). Ownership facts (pid, pgid, wrapper-written `<id>.exit` marker) live in the on-disk metadata and the extension holds no output file descriptors: the spawned command itself redirects output and the wrapper records the exit code. Each activation adopts the still-running records **of this session** from disk — run dirs are named `<session>-<pid>` and only same-session dirs are scanned, so a restart re-adopts the same session's tasks under its new pid while other sessions' tasks stay invisible (no adoption, no UI, no kills, no terminal notifications); a same-process `/reload` or a full Pi restart never kills a running task, and a Pi session shutdown kills this session's running tasks deliberately. Upstream's `reload-shell-owner` lease/handoff protocol (`--survive-reload`) was removed along with its ~1.5k lines: there is exactly one launch path and nothing to negotiate per task.

- **One Windows kill: `taskkill /T /F`** — the old two-phase ladder (graceful `taskkill /T` window-close termination, then `/F` escalation after a grace timer) is gone: console applications do not honor window-close termination, so the graceful phase could neither stop anything on Windows nor leave time to escalate during a session shutdown (the Pi process would exit first and the un-ref'd escalation timer would die with it). One forced tree kill, outcome checked once against the target pid: `taskkill /T /F` exits non-zero when a descendant had already exited between enumeration and termination ("no running instance of the task") even though every live process was killed, so a non-zero exit with a dead target counts as a terminated tree instead of a leak. Cap/timeout notices are appended after the tree is terminated because the child's own `1>` redirection holds the output file locked until then.

- **Platform test suite** (`npm test`) — `tests/registry.test.ts` runs the registry against real processes on the platform it is executed on, with Node's own runner (`node --test` plus its TypeScript transform, so there is no test-runner dependency): completion/exit markers, quoting, timeout and cap kills, detachment across a genuine parent exit, adoption of a dead activation's records, kill of adopted tasks with notification, and no-adoption of terminal records. The two launch races it found — reaping a task while its WMI spawn is still in flight, and flood bytes overwriting cap/timeout notices — had product fixes (see the git history). All tests pass on Linux (16 run, 5 platform-only skips) and on a real Windows 11 VM (20 run, 1 posix-only skip, with `PI_BG_TEST_WINDOWS_BASH` pointing at a PortableGit `bash.exe`); `tests/windows-bash.test.ts` runs its process-level Windows-bash checks only when that variable points at a `bash.exe`.
- **`/clean` command + `bg_clean` tool** — delete finished tasks (`session` / `all` / `<id>`). New file `src/core/task-cleanup.ts`; empty run directories are removed after cleanup (tasks live under `~/.pi/agent/tasks`).
- **Task lookup by name** — `bg_status`, `bg_logs`, `bg_kill` and `/logs`/`/kill` accept the task ID, the task name, or an unambiguous prefix of either (names case-insensitive); the name persists in the task metadata so adopted tasks keep it across a Pi restart, and `bg_run` reports an explicit `Task ID:` line so the agent has the handle for the lookup tools.
- **Task runtime moved to `~/.pi/agent/tasks`** with the PI extension-config pattern (`pi-background-tasks.json`, `tasksDir`).

- **Output cap removed** — the per-task output size cap (previously the `PI_BG_MAX_OUTPUT_BYTES` env var, then the `maxOutputBytes` config key and per-task argument) is gone: a task writes its full output to the on-disk output file without a size bound. The only limits are the `timeoutSeconds` argument and the OS disk space. The 50 KiB model-visible log cap is unchanged.
- **KISS packaging** — single entry point `src/extension.ts`, no `dist/`, no docs tree; one `node:test` platform suite under `tests/` (`npm test`, not shipped to npm); fork identity in `package.json`.
- **Task manager UI** — opens top-right as a fixed 96-column modal (96 % width left the box stuck left on wide terminals); `d` deletes the selected task; both shortcuts registered (Shift↓ / Ctrl+Alt+B); footer options contextual to the selected task; empty-state footer shows only sensible actions; task detail adapts to terminal height (modal title dropped); the empty list drops the redundant subtitle row ("No active shells" directly above "No background tasks in this session") together with that row's gap, and its message keeps a single-space indent; **f** toggles fullscreen (gated on terminal size), **w** toggles output wrap.
- **`--agent` flag** removed from `/bg` (stale).
- **Lazy module loader simplified.**
- **No dead task fields** — `BgTask.eventsAbsPath` and `stderrAbsPath` were declared but never written or read; removed. The model-facing task list stays oldest-first on purpose (it reads as a log) while the overlay is newest-first, now said so in `common.ts`.
- **Dependencies** — pi `^1.8.0` (`pi-ai`, `pi-coding-agent`, `pi-tui`), TypeScript `^7.0.2`, `@types/node ^26.6.11`, typebox `^1.4.8`, biome `^2.6.10`; peer ranges keep `|| ^1.0.0` (installs on pi 1.x, still accepts 0.81.1–0.84.0) because nothing here needs a 1.8-only export. No test-runner dependency: `src/` and `tests/` import each other with `.ts` specifiers (`allowImportingTsExtensions`) and Node 22 resolves them directly; `tsx` was dropped with the switch from `tsx --test` to `node --test`.
- **Windows bash wrapper script** — with `PI_BG_SHELL=bash` on Windows the command now travels in a `<id>.runner.sh` file invoked as `<bash.exe> -- <C:/path/runner.sh>`, not as a `bash -c` argument. Bash builds for Windows parse their command line through the Cygwin runtime, which truncates a quoted argument after about 8 KB and splits unquoted ones at newlines (the bug pi fixed for its own bash tool in 1.8, [#12340](https://github.com/earendil-works/pi/issues/12340)); a script file has no such limit. Before this, Windows bash tasks inherited the cmd runner and handed `/d /s /c` to bash, so they could not run at all. Adoption restores the runner path for bash tasks too, so the script is swept when the task settles; the shell-policy snapshot gained an optional `commandTransport: 'argv' | 'script'` to keep the guidance honest.
- **CHANGELOG.md** — shipped in the package root (`pi.changelogPath`), so pi 1.5+ shows the notes under "Extension Updates" after an npm update.
- **Pi 1.3 → 1.8 audit (2026-12-05)** — the parts of pi 1.4–1.8 that could apply here were reviewed and, except for the Windows bash transport above, do not: `render()` returning cached `readonly string[]` (this UI builds its own arrays and has no `Container`), pi-schema argument validation (every tool schema is plain JSON Schema and `typebox` is imported from the package root), `keyHint()`/`keyText()` (the overlay matches its own raw keys and renders no keybinding hints), `blocked`/`blockedKind` (the manager is an overlay, which ignores them), `pi.appendUsage()` and the `getShellConfig()` transport change (this extension resolves its own shell policy and cannot pass an environment block through WMI `Win32_Process.Create`).
- **biome** lint/format + `tsconfig.json` for `tsc --noEmit`.

## Upstream since the fork base (2.6.9 → 2.6.12)

### 2.6.9 → 2.6.10 (checked 2026-10-17)

All 4 commits are about one new subsystem, **host-api**: an optional EventBus API (request / response / changed channels, leases, cursors, `~1.8k` lines of code plus docs and tests) for **native front ends** (desktop or mobile job panels). Its own docs state it does **not** change the TUI, the registered tools/commands, the dock, notifications or wake-up behavior.

**Not adopted** — it targets a surface this fork does not ship, and its size/complexity contradict the KISS design.

| Commit    | What it is                                                                       | Adopted                                     |
| --------- | -------------------------------------------------------------------------------- | ------------------------------------------- |
| `7781fe3` | land host-api: `host-api.ts`, `host-protocol.ts`, `host-results.ts`, docs, tests | No                                          |
| `1857b3c` | test(host-api): freeze background UI contract and terminal guard                 | No                                          |
| `9923a95` | test(host-api): correct passing group count label                                | No                                          |
| `799182f` | chore(release): bump version to 2.6.10                                           | n/a (this fork uses its own 0.x versioning) |

### 2.6.10 → 2.6.12 (checked 2026-12-05, `main` = `e9d24fe`)

4 commits, 13 files, all inside the **Claude/Anthropic impersonation** subsystem this fork deleted (`src/core/anthropic-attribution.ts`, its docs and its unit test): a Claude Code model policy for `claude-fable-5-2`, advertising Claude Code 2.1.303 for subscription attribution, and the two release bumps.

**Not adopted** — the subsystem does not exist here. Nothing else changed: no touch to `registry`, `common`, `shell-policy`, `detached-spawn`, the UI or the docs this fork keeps, and upstream peer ranges still stop at `^0.84.0`, so this fork remains ahead on pi 1.x support.

| Commit    | What it is                                                      | Adopted                                     |
| --------- | --------------------------------------------------------------- | ------------------------------------------- |
| `252dd3e` | fix(anthropic): Claude Code model policy for `claude-fable-5-2` | No (subsystem removed)                      |
| `11dce47` | chore(release): bump version to 2.6.11                          | n/a (this fork uses its own 0.x versioning) |
| `7e0d6c9` | fix(anthropic): advertise Claude Code 2.1.303 for attribution   | No (subsystem removed)                      |
| `e9d24fe` | chore(release): bump version to 2.6.12                          | n/a (this fork uses its own 0.x versioning) |

### Open pull requests (checked 2026-12-05)

**Policy: only merged upstream commits are candidates.** Open pull requests are reviewed for context, never applied here: unmerged proposals can change or be rejected, and this fork does not carry code that the official project has not accepted.

| PR         | What it is                                         | Applies                                                                                                                                                                                                                              |
| ---------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [#55][p55] | Size the task dock panel to the overlay row budget | No — unmerged, and the dock is not in this fork                                                                                                                                                                                      |
| [#54][p54] | Adopt a running task whose owning process died     | No — unmerged. It also targets upstream's `surviveReload`/`reloadSurvival` handoff, which this fork replaced with unconditional adoption. Its pid-reuse guard is tracked in "Known limits" below so it can be reviewed if it merges. |
| [#50][p50] | Dock colors configurable through `settings.json`   | No — unmerged, and the dock is not in this fork                                                                                                                                                                                      |
| [#49][p49] | Delegate tokenizer calibration for `bg_delegate`   | No — unmerged, and the delegate subsystem is not in this fork                                                                                                                                                                        |

[p55]: https://github.com/ismailsaleekh/pi-background-tasks/pull/55
[p54]: https://github.com/ismailsaleekh/pi-background-tasks/pull/54
[p50]: https://github.com/ismailsaleekh/pi-background-tasks/pull/50
[p49]: https://github.com/ismailsaleekh/pi-background-tasks/pull/49

### Known limits inherited from the pid-only design

Liveness is a pid (POSIX: a process-group id) probe without a process-creation check, so a recycled pid between crashes could make a dead record look alive (a phantom "running" task) or, worse, aim a kill at an unrelated process. Adoption closes records whose process is gone, and the POSIX kill path releases signal authority once the group is observed gone, but neither can tell a recycled id from the original.

Upstream's open PR [#54][p54] proposes a guard for exactly this (`ps -o etime=` compared with the record's age, 60 s tolerance). It is **not** adopted while it stays unmerged, per the policy above; it becomes a candidate for review if upstream merges it.

## Re-checking the divergence

```bash
# inside this repo — everything this fork changed since the import:
git diff --stat 990d60a7f0db3b61af80daf9d35607ff90009d75..HEAD

# from any clone of ismailsaleekh/pi-background-tasks — what upstream
# has done since the fork base (4aceb55):
git log --oneline 4aceb55..main
git diff --stat 4aceb55 main
```
