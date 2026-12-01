# Changelog

All notable changes to agent-windows-doctor are written here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.4.3] - 2026-12-01

- The words of Copilot CLI when it finds no PowerShell: from 1.0.115 each name is followed by `was not found` (`Errors: pwsh.exe: Error: pwsh.exe was not found; powershell.exe: Error: powershell.exe was not found`); up to 1.0.114 it was `spawn pwsh.exe ENOENT` and `spawn powershell.exe ENOENT`. Found by running the e2e against 1.0.114 (the version of the last green run, 23 November), 1.0.115, 1.0.116, 1.0.117 and 1.0.118 installed side by side: 1.0.114 passes, 1.0.115 and every later one fail on the old words, the weekly run on Windows (30 November, Copilot CLI 1.0.117) with them. The `copilot.powershell-not-on-path` finding and page, the prediction (`check`, `check --json`) and the README say both forms; the e2e test accepts either by the version it runs against.
- What did not change: which PowerShell the tool starts. The four PATH layouts put to 1.0.114, 1.0.115 and 1.0.118 gave the same programs: with only `powershell.exe` (Windows PowerShell 5.1) `"powershell.exe" -NoProfile -NoLogo -NonInteractive -Command ...`, with only a `pwsh.exe` `"pwsh.exe" -NoProfile -NoLogo -NonInteractive -Command ...`, with both `pwsh.exe` first, with neither the message above; and a `pwsh.exe` or `powershell.exe` in the project folder alone was started by none. Copilot CLI already fell back to `powershell.exe` when `pwsh.exe` was missing in 1.0.98 and 1.0.114, so the `copilot.pwsh-missing` note is unchanged. The e2e test has a new row for the case that was not covered, only a `pwsh.exe` on PATH.
- 292 tests with the 12 helper files, 280 without them: the same count (the new case is a row of an existing test).

## [1.4.2] - 2026-11-19

- The inventory takes only the folders of `%LOCALAPPDATA%\copilot\pkg\<platform>` that are named for a version as the cache of Copilot CLI. From 1.0.106 that folder also holds `.session-operation-locks` (a folder with a `<version>.lock` file, left after a run); the inventory listed it as a cache with no version. Bisected with side-by-side installs: 1.0.105 has only the version folder; 1.0.106, 1.0.107 and 1.0.114 have both.
- The shell of Gemini CLI: from 0.69.0 a `pwsh.exe` on PATH is started as `pwsh.exe -NoProfile -NonInteractive -Command ...`; 0.68.0 started it as `pwsh.exe -NoProfile -Command ...`, without `-NonInteractive` (`powershell.exe` had `-NonInteractive` in both, and a hook runs as before). The prediction (`check`, `check --json`), the `gemini.powershell-not-on-path` page and the README say so; the e2e test accepts either form by the version it runs against. Bisected by running the e2e against 0.68.0 and 0.69.0 side by side.
- One test added (the cache folder beside `.session-operation-locks`): 280 automated tests (292 with the 12 helper files), 236 passing on Windows and 219 on Linux and macOS without a binary.

## [1.4.1] - 2026-10-28

- `check --live`: the fake APIs read each request as UTF-8 across its chunks. The runs of Gemini CLI and GitHub Copilot CLI take the command line of the PowerShell they started from the tool result in a request, and a character outside ASCII in it (a folder with an accented name, say) that a chunk boundary split in two was read as replacement characters: the report showed that line wrong, and Gemini CLI's run, which compares the whole path with the prediction, said the binary had started another PowerShell. Claude Code's run reads only the tool names of the request and Codex CLI's reads what the binary printed, so neither changes. The tests' copy of the fake APIs had the same fix in 123e5da.
- A test sends the fake Copilot API a request in two chunks cut inside an accented letter. The README's test count is the runner's: 279 automated tests (291 with the 12 helper files), 235 passing on Windows and 218 on Linux and macOS without a binary.

## [1.4.0] - 2026-10-28

- `check --markdown --max <n>` sets how many errors and warnings the short report holds (default 12, minimum 1, whole numbers only). When there are more findings than the cap, the line `- ... and N more (run `agent-windows-doctor check`)` counts against the cap given. Using `--max` without `--markdown` or with a non-positive integer is a usage error (exit 2).
- Contributed by [@yoreva-01](https://github.com/yoreva-01) in [#8](https://github.com/nrzz/agent-windows-doctor/pull/8), for the good first issue [#7](https://github.com/nrzz/agent-windows-doctor/issues/7).

## [1.3.0] - 2026-10-19

- `explain --list <part>` filters the list of findings to every id containing the part, without regard to case and with surrounding whitespace ignored, padded to the longest id shown; `explain --list <agent>.` lists one agent's findings. With `--json`, `{ ok: true, findings: [ { id, title, basis } ] }`. When no id contains the part, exits 1 with a refusal and nearest suggestions (`no finding id contains "<part>"`).
- Contributed by [@yoreva-01](https://github.com/yoreva-01) in [#6](https://github.com/nrzz/agent-windows-doctor/pull/6), for the good first issue [#5](https://github.com/nrzz/agent-windows-doctor/issues/5).

## [1.2.0] - 2026-10-19

- `explain` tells an ambiguous part from an unknown id: a part that several ids contain is refused with every id that contains it, in page order (`explain hook-bash` names the six and says "Give one of them"; `explain .` names all 77), in text and in JSON (`ids` holds those ids and `near` is empty); an unknown id keeps its message with the nearest ids. Both exit 1.
- Contributed by [@yoreva-01](https://github.com/yoreva-01) in [#4](https://github.com/nrzz/agent-windows-doctor/pull/4), for the good first issue [#3](https://github.com/nrzz/agent-windows-doctor/issues/3).

## [1.1.0] - 2026-10-19

- `explain` takes a part of a finding id when exactly one id contains it: `explain shell-path` prints `codex.shell-path-ignored`, `explain sandbox` prints `codex.sandbox-none`, in any case. A whole id still wins, and a part that several ids contain is refused like an unknown id, with the nearest ids as candidates (`explain hook-bash` names the hook-bash-syntax ids; in `--json` they are `near`). `--json` is otherwise unchanged: the page's `id` is the full id.
- Contributed by [@yoreva-01](https://github.com/yoreva-01) in [#2](https://github.com/nrzz/agent-windows-doctor/pull/2), the first outside pull request, for the good first issue [#1](https://github.com/nrzz/agent-windows-doctor/issues/1).

## [1.0.0] - 2026-10-18

- First release. A read-only CLI that says, on Windows, what Claude Code, Codex CLI, Gemini CLI, GitHub Copilot CLI and Cursor each get and why. On Linux and macOS it says there is nothing to check and exits 0.
- `check [--project <dir>] [--agent claude,codex,gemini,copilot,cursor|all] [--json] [--markdown] [--live] [--claude <path>] [--codex <path>] [--gemini <path>] [--copilot <path>]` reports, in this order: the machine (Windows build, the PowerShell editions with their language mode and execution policy, Git for Windows and every `bash.exe` on PATH including the WSL launcher, long paths, `core.autocrlf`, the code page, WSL, Node and npm); every binary, launcher and shim of each agent with its version and which one a terminal runs first; the shell each agent gives the model and how it chose it; the hooks each agent would run and with which shell; Codex on Windows (`CODEX_HOME`, the sandbox it selects, `windows.shell_path`); and, with `--live`, a proof against the real binaries. Every finding has an id of the form `<agent>.<name>`, a severity, what the agent does, the fix and a basis: verified, documented or not verified.
- `check --live` starts each agent's real binary in a throwaway home against a fake API on 127.0.0.1 (no token is spent, no login is needed), reads the shell it gave the model, and compares that with the prediction: "proved with the real <agent> <version>". Before any binary starts a guard checks that every home folder is inside the throwaway folder and every proxy is a closed port. The Cursor CLI is never run.
- `check --markdown` is the short report to paste into any agent: at most 12 findings, 500 characters a line, and exit 0 always.
- `explain <finding-id>` prints what a finding means, what the agent does (each line marked verified, documented or not verified), the fix and the issue or forum threads; `explain --list` lists the 77 ids. `agents [--json]` is the inventory alone. Exit 0 clean, 1 findings, 2 usage; `--json` on every command.
- What the agents do is what the real binaries did, on Windows 11, and in CI on `windows-latest` with the newest release of each: Claude Code 2.1.302 and 2.1.299, Codex CLI 0.163.0, Gemini CLI 0.64.0 and GitHub Copilot CLI 1.0.98. Found on the way: Codex starts a PowerShell by its full path, the first `pwsh.exe` on PATH, else `C:\Program Files\PowerShell\7\pwsh.exe` when that file exists (a path written into Codex: on `windows-latest` it started PowerShell 7 with a PATH that did not list it), else the first `powershell.exe` on PATH, else the one in `System32`, and has no key to choose its shell (`windows.shell_path` is not a key); a Codex hook that exits with 2 does not block on Windows; Gemini CLI and Copilot CLI find their PowerShell by name on PATH, and Copilot CLI runs a `bash` field only with a working bash; a Copilot CLI hook of `.claude/settings.json` is run through PowerShell with `$CLAUDE_PROJECT_DIR` empty; Gemini CLI ends with a libuv assertion when it cannot start PowerShell, with Node 24 (with Node 22 it ended with exit code 0). The Cursor CLI launcher is read from disk and its hooks are documented, not run.
- The Claude Code part and the machine checks are claude-windows-doctor's (its 27 findings, under the ids `claude.<name>`), copied into this repository: `src/sys.mjs`, `src/winpath.mjs`, `src/gitbash.mjs`, `src/facts.mjs`, `src/wsl.mjs`, `src/userenv.mjs`, `src/winenv.mjs` (its reading part), `src/claude-shell.mjs`, `src/claude-settings.mjs` and `src/jsonfile.mjs`, and the table of 129 cases in `test/shell-table.mjs`, which is held to the prediction on a pretend machine; the real-binary checks here put one row for each claim the pages restate. The TOML reader `src/toml.mjs` is codex-config-doctor's.
- Zero tokens for the tool, no dependencies, no network code except the local connection of `check --live`, and nothing written except the throwaway folders of `check --live`.

[1.4.3]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.4.3
[1.4.2]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.4.2
[1.4.1]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.4.1
[1.4.0]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.4.0
[1.3.0]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.3.0
[1.2.0]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.2.0
[1.1.0]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.1.0
[1.0.0]: https://github.com/nrzz/agent-windows-doctor/releases/tag/v1.0.0

[Unreleased]: https://github.com/nrzz/agent-windows-doctor/compare/v1.4.3...HEAD
