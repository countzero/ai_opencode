# OpenCode Configuration

[![Last commit](https://img.shields.io/github/last-commit/countzero/ai_opencode)](https://github.com/countzero/ai_opencode/commits/main) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![GitHub Sponsors](https://img.shields.io/github/sponsors/countzero?label=Sponsor&logo=GitHub)](https://github.com/sponsors/countzero) [![Ko-fi](https://img.shields.io/badge/Ko--fi-Tip-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/finnkumkar)

My global configuration for [OpenCode](https://opencode.ai) on Windows, published so others can take single plugins and skills. The repository is the `~/.config/opencode` directory itself, so OpenCode reads it in place.

## Contents

| Path                            | What it does                                        | Runs on |
| ------------------------------- | --------------------------------------------------- | ------- |
| `plugins/todo-state.js`         | Keeps a todo list for multi-step work in view       | any     |
| `plugins/llama-limits.js`       | Fills llama-server and Strata/Basalt providers      | any     |
| `plugins/background-guard.js`   | Delegates research to capped background subagents   | any     |
| `plugins/local-only-mail.js`    | Keeps Thunderbird mail on local models              | any     |
| `plugins/show-chromium.js`      | Shows a slot's Chromium window that started hidden  | Windows |
| `plugins/retry-heal.js`         | Heals Anthropic rate limits and network outages     | any     |
| `scripts/opencode.ps1`          | Gives every OpenCode window its own Chrome profile  | Windows |
| `tui-plugins/slot-title/`       | Shows the Chrome slot in the terminal title         | Windows |
| `tui-plugins/agent-refresh/`    | Refreshes the agent list after a plugin reload      | any     |
| `tui-plugins/retry-heal/`       | Shows held retries in the title and the session     | any     |
| `.opencode/skills/plan-review/` | Second-pass design review of a plan                 | any     |
| `.opencode/skills/trim-prose/`  | Tightens the comments and docs a branch changes     | bash    |
| `opencode.json`                 | Models, agents, permissions, MCP servers, providers | Windows |
| `cli.json`                      | Theme and the TUI plugins                           | any     |
| `.opencode/AGENTS.md`           | Rules for sessions inside this repository           | any     |

## Reuse a Plugin or Skill

Every plugin states how to install it in its header comment. A skill directory goes into `~/.config/opencode/skills/` to load in every project, or into a project's `.opencode/skills/` to load only there; here the skills sit in `.opencode/skills/`, so they load only when OpenCode runs inside this directory.

The plugins are tested against OpenCode 2.1.0, which `"update": "disable"` keeps in place; a newer 2.x release can break them.

## Install the Whole Configuration

This replaces your own configuration and assumes my setup: Windows, the MCP servers in `opencode.json`, and llama-server hosts on my network.

### 1. Install Prerequisites

Download and install the latest versions:

* [Git](https://git-scm.com/download)
* [Node.js LTS](https://nodejs.org/en/download), installed to `C:\Program Files\nodejs`, whose `npx` starts the `chrome-devtools` MCP server
* OpenCode 2, through npm: `npm -g install @opencode/cli@2`; the `@2` keeps a future major release from arriving unasked
* [Chromium](https://www.chromium.org/getting-involved/download-chromium/), installed per user to `C:\Users\<name>\AppData\Local\Chromium`

### 2. Clone the repository from GitHub

Move an existing configuration aside, then clone the repository into its place:

```PowerShell
Rename-Item "$HOME\.config\opencode" "opencode.backup" -ErrorAction SilentlyContinue
git clone https://github.com/countzero/ai_opencode.git "$HOME\.config\opencode"
```

### 3. Add the secrets

Secrets never enter the repository. `opencode.json` reads them from files under `~/.secrets` via `{file:…}`:

| File                         | Used by                                                                    |
| ---------------------------- | -------------------------------------------------------------------------- |
| `~/.secrets/windows-mcp-key` | Bearer token of the `windows-mcp` and `windows-mcp-evaluation` MCP servers |

Create each file with the value as its only content:

```PowerShell
New-Item -ItemType Directory -Force "$HOME\.secrets" | Out-Null
Set-Content -NoNewline "$HOME\.secrets\windows-mcp-key" "<token>"
```

A missing file leaves its value empty and logs a warning; `windows-mcp` and `windows-mcp-evaluation` then fail to authenticate.

### 4. Disable the service

```PowerShell
opencode service set disabled true
```

By default all OpenCode windows share one background service, and its MCP servers would hand every window the same Chrome slot. Without the service, each window starts a private server that inherits the window's environment and ends with it. This costs `/pair` and attaching a second client to a running session.

### 5. Add the launcher

Add these lines to the PowerShell profile (`$PROFILE.CurrentUserAllHosts`), so `opencode` runs through the launcher that claims a Chrome slot and applies an optional launch model, and `oc` is short for it:

```PowerShell
function opencode { & "$HOME\.config\opencode\scripts\opencode.ps1" @args }
function oc { opencode @args }
```

`oc` is a function rather than an alias because `Set-Alias` autoloads `Microsoft.PowerShell.Utility` and costs about 26 ms at startup.

### 6. Install the plugin

```PowerShell
opencode plugin add opencode-claude-auth@3.0.0
```

OpenCode installs the plugins named in `opencode.json` into `~/.cache/opencode/npm` on its own, but on Windows the first install of this one takes about a minute, and OpenCode gives plugins 5 s to activate: every start fails with "Location plugins did not finish activating" and abandons the install halfway. `plugin add` runs the same install in the foreground; once it is cached, startup takes a second. Repeat it after changing the plugin's version in `opencode.json`.

### 7. Start OpenCode

Start OpenCode in any project directory:

```PowerShell
opencode
```

OpenCode writes `service.json` into this directory; the `.gitignore` keeps it out.

On the first start, log in once:

1. `/connect`, then **Anthropic**, then **Import Claude Code subscription**. This reads `~/.claude/.credentials.json`, so Claude Code must be logged in.
2. `opencode mcp auth atlassian` in a shell, for the Atlassian MCP server.

## Usage

### Chrome profile slots

The launcher claims the lowest free slot `N` for its window and runs the `chrome-devtools` MCP server on the profile `~/.cache/chrome-devtools-mcp/opencode-profile-N`. Parallel instances therefore never share a browser, and a slot keeps its logins between sessions. The launcher passes the slot on as `$env:CHROME_SLOT`, which `opencode.json` reads. The window title shows the slot as a `[N]` prefix, and every agent shell sees it as `$env:CHROME_SLOT`.

To prefer a specific slot, set it before starting:

```PowerShell
$env:CHROME_SLOT = '3'; opencode
```

> [!NOTE]
> The preference is honored only while the slot is free; a taken slot falls back to the lowest free one. A slot is released when its window ends, however it ends. An OpenCode started without the launcher, from `cmd` or inside an agent shell, gets no slot of its own.

> [!NOTE]
> On Windows a slot's Chromium can start with its window hidden, mostly after a previous run that OpenCode ended with `taskkill /F`. [`plugins/show-chromium.js`](./plugins/show-chromium.js) shows it at the bottom of the Z-order, behind every other window, and moves it onto the primary screen when it sits off every screen, without taking the focus. It does so when a `chrome-devtools` call finds a browser it has not shown yet, the first or a relaunched one, and after every `new_page`. A minimized window stays minimized, since restoring one makes Chromium take the focus.

The mechanics are the header comments of [`scripts/opencode.ps1`](./scripts/opencode.ps1) and [`tui-plugins/slot-title/`](./tui-plugins/slot-title/).

### Launch model

The v2 full-screen TUI has no `--model` flag, and an agent's `model` outranks the root `model`, so changing the root key alone would not reach the TUI; `opencode.json` pins `build` and `plan`. To start a window on another model, set `OPENCODE_MODEL` to a `provider/model` or `provider/model#variant` reference before `oc`:

```PowerShell
$env:OPENCODE_MODEL = 'openrouter/deepseek/deepseek-v4.1-flash-1017#max'
oc
```

The launcher turns that into a higher-priority `OPENCODE_CONFIG_CONTENT` layer for `build` and `plan`; unset, the pins decide. When set, the `#variant` suffix is kept. The route needs the private server from step 4: with the shared service running, the server does not see the window's environment. It applies to the whole process tree, so subagents inherit the model unless they pin one; `mail` keeps its local model. A variant already remembered in `model.json` wins over the one in the reference. An explicit `OPENCODE_CONFIG_CONTENT` wins over the launcher's template.

> [!NOTE]
> `OPENCODE_CONFIG_CONTENT` is undocumented in OpenCode 2.1 and may change; re-check the launch model after an OpenCode upgrade. The hook lives in [`scripts/opencode.ps1`](./scripts/opencode.ps1), so starting `opencode.exe` directly bypasses it. The launcher does not check the reference against the model list.

### Local models

A `llama.cpp@…`, `strata@…` or `basalt@…` provider in `opencode.json` carries only its `baseURL`. At startup, [`plugins/llama-limits.js`](./plugins/llama-limits.js) asks each llama-server router for the models of its preset file, and each [Strata](https://github.com/Niko1221/Strata) or [Basalt](https://github.com/jesdga95/basalt) server (a Strata fork for NVIDIA Blackwell, which listens one port up) for its loaded model, and adds them with their context limit and input modalities. Such a model also gets the reasoning variants `none`, `low`, `medium` and `high`, and an output limit of 32,000 tokens, because the server refuses a request whose prompt plus output passes the context. A server that does not answer within a second shows no models.

> [!NOTE]
> The list is read at startup: after starting a server or editing a preset, restart OpenCode. `opencode run` checks its model before the list arrives and reports "Model unavailable"; the TUI is not affected.

### Mail

The `mail` agent reads Thunderbird mail, calendars and contacts on a local model and changes nothing. It talks to the [Commonpost MCP add-on](https://github.com/commonpost/thunderbird-mcp) through the `commonpost-mail` server, which is off until connected in `/mcps`.

Setup, once:

1. Download `commonpost-mcp-v<version>.xpi` and `mcp-bridge.cjs` from the [latest release](https://github.com/commonpost/thunderbird-mcp/releases/latest) into `~/commonpost-mcp/`, and check both with `gh attestation verify <file> --repo commonpost/thunderbird-mcp`.
2. In Thunderbird: Tools > Add-ons and Themes > gear menu > Install Add-on From File, pick the `.xpi`, restart Thunderbird.
3. In the add-on's options page, choose the accounts the assistant may read, turn off every tool that writes, and keep **Block skipReview** on.

Use: connect `commonpost-mail` in `/mcps` and pick a local model. While it is connected, the agent list offers only `mail`, and new sessions start in it; disconnecting it brings back `build` and `plan`. A session already open keeps its agent. [`tui-plugins/agent-refresh`](./tui-plugins/agent-refresh/tui.js) makes the TUI pick up the switch without a restart.

[`plugins/local-only-mail.js`](./plugins/local-only-mail.js) keeps the mail local:

* The mail tools exist only in the `mail` agent, and only for a `llama.cpp@…`, `strata@…` or `basalt@…` model; the agent refuses to run on any other.
* A session that has touched mail never sends its history elsewhere: switching it to another agent on a cloud model, or compacting it there, fails with an error that says why. Its title is set without a model. Forks and subagent sessions started from it inherit this.
* `saveAttachments` is refused, so reading a message writes no files.

> [!NOTE]
> The bridge does not update itself. When the add-on's options page (section Bridge) recommends a newer one, replace `~/commonpost-mcp/mcp-bridge.cjs` and reconnect the server.

### Background subagents

The agent can start a subagent in the background and keep talking; its result arrives as a separate message when it finishes. **Ctrl+B** moves a running foreground subagent to the background. **Ctrl+D** on a running subagent in the composer's subagent list interrupts just that one; **Esc** interrupts the session.

[`plugins/background-guard.js`](./plugins/background-guard.js) allows background tasks only for the read-only `explore` agent and the two pr-audit workers, at most 20 running per session; a background call for another agent or beyond the cap fails with an error that tells the agent to run it in the foreground. It also asks the agent to announce what it starts and to report once all results are in.

`opencode.json` denies `explore` the shell's web commands (`Invoke-WebRequest`, `curl`, `wget` and their aliases), so it fetches pages with `webfetch`.

`build` and `plan` get a delegation policy in their system prompt: research, web lookups, fact checks, reviews and the exploration of separate areas go to background `explore` agents without being asked, one per independent track, sized to the task (none for a simple fact, two to four for a comparison, five or more for broad research), with every factual claim marked VERIFIED, NOT FOUND or CONTRADICTED. Edits, sequential work and small tasks stay in the session. On a local model (`llama.cpp@…`, `strata@…`, `basalt@…`) the cap is 3: Basalt answers one request at a time and keeps 4 conversations in RAM (ai_basalt's preset), and llama-server runs 4 slots by default; the session holds one of them.

> [!NOTE]
> Browser work stays in the foreground: one OpenCode window has one Chrome profile, and parallel browser tasks would collide on it.

### Unparseable shell commands

A shell command OpenCode's scanner cannot parse fails at once, for every agent, and the agent rewrites it. Typical causes are a typographic quote or dash anywhere in a PowerShell command, even inside a string, and a syntax error. Otherwise OpenCode would ask to access the external directory `*`, a prompt that comes back however it is answered.

The `shell` deny rule `refuse-unscannable-commands` in `opencode.json` does this. It matches no real command; OpenCode refuses what it cannot check as soon as any `shell` deny rule exists. A project or agent rule that allows `shell` on `*` cancels it.

### Rate limits and outages

OpenCode gives every model call 10 retries; then the turn fails and the agent waits for a message, however soon the provider would answer again. For the `anthropic` provider, [`plugins/retry-heal.js`](./plugins/retry-heal.js) changes that:

* The first 5 retries of a rate limit or server error wait 90 s, whatever the provider's `retry-after` asks: [switch_claude_account](https://github.com/countzero/switch_claude_account)'s `sca monitor` rotates to a free account within a minute. Network errors keep OpenCode's own 2–30 s schedule.
* After that, the retry is held instead of spent. Every 90 s one probe for all held sessions replays a held request with a single output token; a success, sca switching accounts, the `retry-after` time passing or a new message releases it. A network hold waits until `api.anthropic.com` answers.
* A turn that fails anyway gets a "continue" once the provider answers again, up to 5 times in a row. A subagent's parent is told not to relaunch the held child.

[`tui-plugins/retry-heal`](./tui-plugins/retry-heal/tui.tsx) shows this, since OpenCode's own retry line disappears during a hold: the window title reads `[1] OC | ↻ 89s | <title>` (`×` for the network), and a line above the prompt names every held session of the shown family with its retry count. Esc ends a hold like any turn.

> [!NOTE]
> A successful probe runs the held request once with one output token; a refused one is not processed. The hold reads `~/.claude/.credentials.json` and `.sca-state.json` (under `CLAUDE_CONFIG_DIR` when set) and never refreshes a token.

### Change the configuration

Edit the files in place. OpenCode reloads the configuration and plugins when they change and keeps the last good version if a reload fails; restart it if a change does not show (#56421). Machine-specific values go through `{env:…}` or `{file:…}` rather than into the file, so the same `opencode.json` works on every machine; paths use `C:/Users/{env:USERNAME}/…`, because the backslashes in `USERPROFILE` would break the JSON.

## License

[MIT](./LICENSE)

## Support

If a plugin or skill here saves you a hassle, consider supporting future work:

- [GitHub Sponsors](https://github.com/sponsors/countzero): recurring or one-time.
- [Ko-fi](https://ko-fi.com/finnkumkar): one-time tip, no signup required.

<a href="https://ko-fi.com/finnkumkar"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=6" alt="Support on Ko-fi" width="180"></a>
