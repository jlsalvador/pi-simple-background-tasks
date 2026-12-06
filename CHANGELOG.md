# Changelog

## [Unreleased]

## [0.6.0] - 2026-12-06

### Changed

- **Dependencies:** `@earendil-works/pi-*` 1.8.0 (was 1.3.0), `@biomejs/biome` 2.6.10, `typebox` 1.4.8 and `@types/node` 26.6.11, all via `ncu -u`; `biome.json` migrated to the 2.6 schema and the Markdown tables reformatted. Nothing in the extension needed a pi 1.4–1.8 API change; the audit is recorded in [FORK-CHANGES.md](FORK-CHANGES.md).
- **Windows Git Bash tasks now run.** With `PI_BG_SHELL=bash` on Windows the command travels in a `<id>.runner.sh` wrapper script invoked as `<bash.exe> -- <C:/path/runner.sh>` instead of a `bash -c` argument. Bash builds for Windows truncate a quoted command line past about 8 KB and split unquoted ones at newlines, so the script file carries the command instead; before this, the task inherited the `cmd` runner and handed `/d /s /c` to bash, so it could not start at all. The runner script is restored on adoption and swept when the task settles.
- **Changelog:** the package now ships this file so pi 1.5+ shows what changed under "Extension Updates" after a `pi update --extensions` or npm update.

### Docs

- **Upstream resync to `v2.6.12`:** [FORK-CHANGES.md](FORK-CHANGES.md) now tracks upstream through `e9d24fe`. The four commits after `v2.6.10` are Claude/Anthropic attribution fixes (a subsystem this fork does not ship) plus release bumps, so there is nothing to merge. The document also states the rule now applied: only merged upstream commits are candidates, and open pull requests are reviewed for context but never applied (PR #54's pid-reuse guard stays under "Known limits" until it merges). No source changes.

### Fixed

- **Windows kills no longer fail on an already-exited descendant.** `taskkill /T /F` exits non-zero when a child process disappeared between its tree enumeration and the termination round, even though the whole remaining tree — target included — was terminated. The recorded outcome now checks the target pid instead of trusting that exit code, so a stop no longer reports "Descendant processes may have leaked" for a successfully killed tree.
- **Cleanup removes the bash runner script too**, so a `<id>.runner.sh` left by an adopted Windows bash task cannot keep its run directory from being pruned.
- **Test suite:** the spawner test process runs on `node` with the suite's transform flags instead of `npx tsx` (no test-runner dependency and no network), and the Windows cleanup assertions wait for the best-effort run-dir pruning instead of sampling it once.

## [0.5.0] - 2026-11-04

### Changed

- Adopt only this session's tasks from disk (run directories are `<session>-<pid>`), ending the cross-session leak.
- Resolve tasks by name, name prefix or ID in `bg_status`, `bg_logs`, `bg_kill`, `/logs` and `/kill`.
- Order task lists by `endTime ?? startTime`, oldest first for the model and newest first in the overlay.
- Show the running task count in the Pi footer.
- Drop the redundant title on an empty task list and the never-written `eventsAbsPath`/`stderrAbsPath` task fields.
- Run the test suite with `node --test` instead of `tsx`.
