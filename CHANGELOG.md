# Changelog

This changelog follows [Common Changelog](https://common-changelog.org) and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.6.4] - 2027-01-01

### Fixed

- Fail a shell command that OpenCode's scanner cannot parse, typically one with a typographic quote or dash, at once for every agent instead of only for `explore`: a `shell` deny rule in `opencode.json` that matches no real command replaces the prompt to access the external directory `*` ([`1caed6d`](https://github.com/countzero/ai_opencode/commit/1caed6d))

## [2.6.3] - 2026-12-31

### Fixed

- Allow edits in every project under `D:/Arbeit` by dropping the deny rule from `opencode.json`: it was meant for sibling projects only, but since OpenCode 2.7.0 absolute rules also match files inside the current project, so it blocked every edit there ([`2b879bb`](https://github.com/countzero/ai_opencode/commit/2b879bb))

## [2.6.2] - 2026-12-27

### Changed

- Run the default model and the `build` and `plan` agents on Claude Opus 5.6 at medium effort in `opencode.json`, instead of Claude Opus 5.5 at high effort ([`0c9c93b`](https://github.com/countzero/ai_opencode/commit/0c9c93b), [`4d9df41`](https://github.com/countzero/ai_opencode/commit/4d9df41))

### Fixed

- Restate open todos with each new prompt in `plugins/todo-state.js`, since a turn of fewer than four steps ended without a reminder ([`4e756e7`](https://github.com/countzero/ai_opencode/commit/4e756e7))
- Drop a todo list in `plugins/todo-state.js` only after five prompts in a row without an update, instead of two, which lost a live list over two quick questions ([`4e756e7`](https://github.com/countzero/ai_opencode/commit/4e756e7))
- Withdraw the reminder of `plugins/todo-state.js` on every list update, since one written in the same step kept showing finished items as open ([`4e756e7`](https://github.com/countzero/ai_opencode/commit/4e756e7))

## [2.6.1] - 2026-12-02

### Changed

- Shorten the window-title marker of `tui-plugins/retry-heal/` to the countdown (`[1] OC | ↻ 89s | <title>`) and keep the retry count in the line above the prompt ([`6315a48`](https://github.com/countzero/ai_opencode/commit/6315a48))

### Fixed

- Fail a shell command of an `explore` agent that OpenCode's scanner cannot parse, typically a PowerShell syntax error, at once instead of asking to access the external directory `*`, a prompt that held background agents and that no allow rule matches: `opencode.json` now denies `explore` the shell's web commands, so it fetches pages with `webfetch` ([`7f127a3`](https://github.com/countzero/ai_opencode/commit/7f127a3))

## [2.6.0] - 2026-11-20

### Added

- Keep Anthropic sessions alive through rate limits and network outages with `plugins/retry-heal.js`: the first 5 retries of a rate limit wait 90 s whatever `retry-after` asks, later ones hold until a probe of the real request succeeds, `sca` switches accounts, `retry-after` passes or the user types, and a turn that fails anyway is continued; `tui-plugins/retry-heal/` shows the hold in the window title (`↻ #3 in 89s`, `×` for the network) and above the prompt ([`2ad4f0a`](https://github.com/countzero/ai_opencode/commit/2ad4f0a))

### Changed

- Keep a background subagent's slot in `plugins/background-guard.js` for 6 h instead of 1 h, so a child that `retry-heal` holds still counts against the cap ([`2ad4f0a`](https://github.com/countzero/ai_opencode/commit/2ad4f0a))

## [2.5.1] - 2026-11-17

### Fixed

- Show a hidden `chrome-devtools` Chromium window at the bottom of the Z-order and leave a minimized one alone, in `scripts/show-chromium.ps1`: restoring a minimized window made Chromium take the focus, and a window shown on top covered the user's work ([`c8f8773`](https://github.com/countzero/ai_opencode/commit/c8f8773))

## [2.5.0] - 2026-11-17

### Added

- Add the `windows-mcp-evaluation` MCP server for the Windows VM of `vm_engine_evaluation` at `http://10.0.0.62:8000/mcp`, disabled like `windows-mcp` and authenticated with the same `~/.secrets/windows-mcp-key` ([`5ce01f7`](https://github.com/countzero/ai_opencode/commit/5ce01f7))

### Fixed

- Start OpenCode in a UNC path such as `\\server\share` instead of `C:\Windows`: `scripts/opencode.ps1` now runs `opencode.exe` directly instead of npm's `opencode.cmd`, whose `cmd.exe` cannot start in a UNC path ([`4d8843d`](https://github.com/countzero/ai_opencode/commit/4d8843d))

## [2.4.2] - 2026-11-16

### Changed

- Move the Atlassian MCP server to `https://mcp.atlassian.com/v2/mcp?tools=all`, since Atlassian removes the v1 endpoint on 2027-03-01; `tools=all` keeps the flat tool list, and v2 needs a fresh `opencode mcp auth atlassian` ([`f6bc6ae`](https://github.com/countzero/ai_opencode/commit/f6bc6ae))

## [2.4.1] - 2026-11-10

### Fixed

- Restore a minimized `chrome-devtools` Chromium window, move one off every screen onto the primary screen, and show the window of a browser the MCP relaunched through any tool, not only `new_page`, in `plugins/show-chromium.js` and `scripts/show-chromium.ps1` ([`8b54c9a`](https://github.com/countzero/ai_opencode/commit/8b54c9a))

## [2.4.0] - 2026-11-10

### Added

- Show a slot's `chrome-devtools` Chromium window when it starts hidden, through `plugins/show-chromium.js` and `scripts/show-chromium.ps1`, after a session's first `chrome-devtools` call and every `new_page`, without taking the focus: Puppeteer launches Chromium with `windowsHide: true`, and after a run that OpenCode ended with `taskkill /F` the window often stayed hidden ([`2b20ce6`](https://github.com/countzero/ai_opencode/commit/2b20ce6))

## [2.3.2] - 2026-11-10

### Fixed

- Make Claude Fable 5.2 usable by reporting Claude Code 2.1.322 through `ANTHROPIC_CLI_VERSION` in `scripts/opencode.ps1`: `opencode-claude-auth` 3.0.0 sends 2.1.280, and Anthropic requires 2.1.290 ([`37257a6`](https://github.com/countzero/ai_opencode/commit/37257a6))

## [2.3.1] - 2026-11-07

### Fixed

- Keep each window's `chrome-devtools` Chromium open by never unloading an idle location (`experimental.location_idle_timeout: false` in `opencode.json`): after 60 idle minutes OpenCode stopped a directory's MCP servers, and chrome-devtools-mcp closed the browser it had launched ([`8f90b52`](https://github.com/countzero/ai_opencode/commit/8f90b52))

## [2.3.0] - 2026-11-05

### Changed

- Delegate research, web lookups, fact checks, reviews and the exploration of separate areas to parallel background `explore` agents without being asked, through a policy in the system prompt of `build` and `plan` from `plugins/background-guard.js` that sizes the number to the task, and cap a session on a local model at 3 background agents, since Basalt answers one request at a time and keeps 4 conversations in RAM ([`7b15948`](https://github.com/countzero/ai_opencode/commit/7b15948))

### Added

- Ask for a todo list in `plugins/todo-state.js` when a `build` or `plan` turn reaches two tool steps without one, and tell `plan` that the list is session state, not a plan file, since Plan mode wrote one in only 23 of 65 multi-step turns ([`f64f707`](https://github.com/countzero/ai_opencode/commit/f64f707))

### Fixed

- Describe Basalt as a Strata fork for NVIDIA Blackwell rather than Strata's new name in `README.md`, `opencode.json` and `plugins/llama-limits.js` ([`ea747f8`](https://github.com/countzero/ai_opencode/commit/ea747f8))

## [2.2.0] - 2026-11-04

### Added

- Restate a todo list that has gone four steps without an update in `plugins/todo-state.js`, as a session instruction entry that OpenCode keeps in the history as a system message, so the list stays in view on Anthropic, OpenRouter and the local servers without costing the prompt cache; each reminder shows as an "Instructions updated: api/todo" notice ([`209d1f3`](https://github.com/countzero/ai_opencode/commit/209d1f3))

## [2.1.1] - 2026-11-03

### Added

- Add the `basalt@Laptop-Finn` provider for the renamed Strata server, Basalt, on port 8084, and let `plugins/local-only-mail.js` treat `basalt@…` as local

### Fixed

- Pin the `mail` agent to `basalt@Laptop-Finn`, since `strata@Laptop-Finn` no longer serves its model and the agent fell back to the default Opus
- Drop the todo re-statement in `plugins/todo-state.js`, which evicted the prompt cache on every turn under OpenCode 2 and tripled the weekly Anthropic quota for the same work ([`9d26c62`](https://github.com/countzero/ai_opencode/commit/9d26c62))

## [2.1.0] - 2026-10-27

### Added

- Start the TUI on a chosen model through `OPENCODE_MODEL`, which the launcher applies to `build` and `plan`, keeps the variant, and restores the environment after the window exits ([`1d31006`](https://github.com/countzero/ai_opencode/commit/1d31006))

## [2.0.0] - 2026-10-20

_This version runs on OpenCode 2.1 only. Follow README.md → *Install the Whole Configuration* from step 1: install `@opencode/cli@2`, disable the service, add the launcher to the PowerShell profile and run `opencode plugin add opencode-claude-auth@3.0.0`. A machine on OpenCode 1.x stays on the tag `v1.19.3-final`._

### Changed

- **Breaking:** port the configuration to OpenCode 2: the plugins use the `{ id, setup }` API, and the TUI settings move from `tui.json` to `cli.json` ([`1c4e7c8`](https://github.com/countzero/ai_opencode/commit/1c4e7c8))
- **Breaking:** claim the Chrome slot in the launcher `scripts/opencode.ps1` instead of `plugins/chrome-slot.js`, and show it in the terminal title through `tui-plugins/slot-title/` ([`1c4e7c8`](https://github.com/countzero/ai_opencode/commit/1c4e7c8))
- **Breaking:** rename the repository to `ai_opencode` ([`6fd4027`](https://github.com/countzero/ai_opencode/commit/6fd4027))
- Move agents, permissions and MCP servers in `opencode.json` to the V2 layout ([`4d0dda9`](https://github.com/countzero/ai_opencode/commit/4d0dda9), [`85744b1`](https://github.com/countzero/ai_opencode/commit/85744b1))
- Keep the todo list in view again with `plugins/todo-state.js` on OpenCode 2.1's `todowrite`, and require a list for any task of more than one step ([`0fdb8a0`](https://github.com/countzero/ai_opencode/commit/0fdb8a0), [`ceaaf91`](https://github.com/countzero/ai_opencode/commit/ceaaf91))
- Cycle agents with Tab as well as Shift+Tab ([`81e8f08`](https://github.com/countzero/ai_opencode/commit/81e8f08))
- Turn off the TUI tab strip, so each window keeps one session ([`0bf5a40`](https://github.com/countzero/ai_opencode/commit/0bf5a40))
- Run the `blender` MCP server on Blender's own `blmcp` ([`05a076f`](https://github.com/countzero/ai_opencode/commit/05a076f))

### Added

- Add the read-only `mail` agent for Thunderbird through the Commonpost MCP add-on, with `plugins/local-only-mail.js` keeping mail on local models and offering only `mail` while `commonpost-mail` is connected ([`4d0dda9`](https://github.com/countzero/ai_opencode/commit/4d0dda9), [`29aafbd`](https://github.com/countzero/ai_opencode/commit/29aafbd), [`8187fd6`](https://github.com/countzero/ai_opencode/commit/8187fd6), [`93d1a63`](https://github.com/countzero/ai_opencode/commit/93d1a63))
- Add `tui-plugins/agent-refresh/`, which refreshes the agent list after a plugin reload without a restart ([`f774594`](https://github.com/countzero/ai_opencode/commit/f774594))
- Detect Strata servers in `plugins/llama-limits.js` with their loaded model's context, image input and reasoning variants, and add the `strata@Laptop-Finn` provider ([`eb4f26d`](https://github.com/countzero/ai_opencode/commit/eb4f26d))

[2.6.4]: https://github.com/countzero/ai_opencode/releases/tag/v2.6.4
[2.6.3]: https://github.com/countzero/ai_opencode/releases/tag/v2.6.3
[2.6.2]: https://github.com/countzero/ai_opencode/releases/tag/v2.6.2
[2.6.1]: https://github.com/countzero/ai_opencode/releases/tag/v2.6.1
[2.6.0]: https://github.com/countzero/ai_opencode/releases/tag/v2.6.0
[2.5.1]: https://github.com/countzero/ai_opencode/releases/tag/v2.5.1
[2.5.0]: https://github.com/countzero/ai_opencode/releases/tag/v2.5.0
[2.4.2]: https://github.com/countzero/ai_opencode/releases/tag/v2.4.2
[2.4.1]: https://github.com/countzero/ai_opencode/releases/tag/v2.4.1
[2.4.0]: https://github.com/countzero/ai_opencode/releases/tag/v2.4.0
[2.3.2]: https://github.com/countzero/ai_opencode/releases/tag/v2.3.2
[2.3.1]: https://github.com/countzero/ai_opencode/releases/tag/v2.3.1
[2.3.0]: https://github.com/countzero/ai_opencode/releases/tag/v2.3.0
[2.2.0]: https://github.com/countzero/ai_opencode/releases/tag/v2.2.0
[2.1.1]: https://github.com/countzero/ai_opencode/releases/tag/v2.1.1
[2.1.0]: https://github.com/countzero/ai_opencode/releases/tag/v2.1.0
[2.0.0]: https://github.com/countzero/ai_opencode/releases/tag/v2.0.0
