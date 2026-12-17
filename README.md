# hermes-cursor-acp

Use your Cursor subscription in [Hermes Agent](https://github.com/NousResearch/hermes-agent) through the Cursor CLI's Agent Client Protocol (ACP) server.
Hermes keeps its tools, approvals, memory, and skills. Cursor supplies the model.

[Install](#install) · [Choose a model](#choose-a-model) · [Check plan usage](#check-plan-usage) · [Troubleshoot](#troubleshoot)

| Feature | macOS | Linux | Windows |
| --- | --- | --- | --- |
| Subscription chat and live model discovery | Yes | Yes | Yes |
| Cursor plan percentages | Opt-in | Unavailable | Unavailable |
| Per-turn token counts and cost from ACP | Unavailable | Unavailable | Unavailable |

## Ask an agent to set it up

Copy this prompt into Hermes or another agent with terminal access on the target machine. No edits needed.

```text
Set up Cursor ACP for my active Hermes profile on this machine.
Detect Linux, macOS, or Windows and use the local shell. Check for Git,
Hermes and the official Cursor CLI. Install missing prerequisites from
official sources. Use my Cursor subscription login, never an API key.
Pause for me to sign in or approve any trust or security prompt.

Install the latest main directly from GitHub, without a wrapper:
hermes plugins install https://github.com/neerazz/hermes-cursor-acp --enable
If already installed from that repo, use hermes plugins update cursor-acp
and enable it if disabled. Preserve local edits and my default model.

In a fresh Hermes session, discover Cursor models and test one with a
short, non-sensitive prompt. Verify cursor-acp served it without fallback.
Report the installed revision, tested model and how to select it in /model.
If blocked, tell me the exact next step instead of claiming success.
```

## Install

With [Hermes](https://hermes-agent.nousresearch.com/docs) and the [Cursor CLI](https://cursor.com/cli) installed and signed in, run this on macOS, Linux, or Windows:

```bash
hermes plugins install https://github.com/neerazz/hermes-cursor-acp --enable
```

Hermes installs directly from this repository's `main` branch and uses your Cursor subscription. No Cursor API key, npm installer, or extra session wrapper is required.
If signed out, run `cursor-agent login` (`cursor-agent.cmd login` in PowerShell).
Start a new Hermes session and select **Cursor Subscription (ACP)** in `/model`.
To pull the latest changes later, run `hermes plugins update cursor-acp`.

### Windows workspace trust

If Cursor reports `Workspace Trust Required`, inspect the private workspace named in the error
(normally `cache\cursor-acp-workspace` under your Hermes home). Run `cursor-agent.cmd` in that
directory and approve it interactively only if you recognize it. Retry `/model` in a new session.
You do not need to trust your project directory or disable tool approvals.

## GitHub Packages (optional)

On macOS and Linux, `npx hermes-cursor-acp` is an optional installer (Node.js 18+).
The [GitHub package](https://github.com/neerazz/hermes-cursor-acp/pkgs/npm/hermes-cursor-acp) uses the separate name `@neerazz/hermes-cursor-acp`.
GitHub requires authentication even for public package downloads: use a personal access token (classic) with `read:packages` as the password when prompted.
Authenticate through npm, then run either scoped command:

```bash
npm login --scope=@neerazz --auth-type=legacy --registry=https://npm.pkg.github.com
npx --registry=https://npm.pkg.github.com @neerazz/hermes-cursor-acp
# Equivalent npm exec command:
npm exec --registry=https://npm.pkg.github.com --package=@neerazz/hermes-cursor-acp -- hermes-cursor-acp
```

Keep the token in npm's authentication configuration; never pass it to the plugin or commit it.
The plugin does not collect GitHub credentials. See [GitHub's npm registry documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry) for authentication details.

## Choose a model

Open `/model` in Hermes and choose **Cursor Subscription (ACP)**.
The plugin discovers exact model IDs from the live ACP catalog, including variant parameters; it does not maintain a fixed model list.
Use an ID shown there with `hermes --provider cursor-acp -m 'MODEL_ID'`, replacing `MODEL_ID` and keeping the quotes.
Existing bare model names still select the first advertised variant. A qualified ID must match exactly; unknown IDs fail instead of silently selecting another variant.
CLI `models` output can contain marketing aliases that ACP does not accept.
If discovery fails, the plugin warns and returns an empty list rather than inventing fallback models.

## What works, and what does not

Hermes executes bridged tool calls under its own approvals. Some models refuse the bridge or emit unusable calls; task completion is not guaranteed.
Cursor's native tools are denied through `.cursor/cli.json` in a private workspace.
This is a CLI permission boundary, **not an OS sandbox**, and future Cursor changes could break it.
Conversation text, tool schemas, and tool results sent to the model pass through Cursor.
Each turn starts a new ACP session, which adds latency. ACP does not report per-turn token counts or cost. A zero in Hermes does not mean the request was free.

## Check plan usage

On macOS, run `HERMES_CURSOR_ACCOUNT_USAGE=1 hermes usage` with Cursor ACP selected. For `/usage` in chat, start Hermes with `HERMES_CURSOR_ACCOUNT_USAGE=1 hermes`.
This optional lookup reads the Cursor CLI login token from macOS Keychain and sends it to Cursor's undocumented dashboard endpoint. It is off by default and is never required for chat.

**Cursor models** (including Grok and Composer) and **Other models** are separate billing-cycle percentages, rounded up. For example, 0.29% displays as 1%. The reset date appears when Cursor supplies it.
If the lookup is unavailable, check your Cursor dashboard. A missing percentage is not zero.

Thanks to [FeRHeDio for the account usage integration](https://github.com/neerazz/hermes-cursor-acp/pull/3).

## Troubleshoot

```bash
hermes plugins show cursor-acp
cursor-agent status
cursor-agent models
```

`show` checks plugin state, `status` checks the Cursor login, and `models` checks CLI access, not ACP ID compatibility.
Executable lookup order: `HERMES_CURSOR_ACP_COMMAND`, `CURSOR_AGENT_PATH`, `cursor-agent` on `PATH`, `~/.local/bin/cursor-agent`, legacy `agent` on `PATH`, then `~/.local/bin/agent`.
If `agent` belongs to another product, set `HERMES_CURSOR_ACP_COMMAND` to the absolute Cursor CLI path before running the installer and Hermes.
For an empty catalog, confirm that executable, run its `login` command, and retry discovery in Hermes.
Do not allow Cursor native tools to work around a bridge failure; report a redacted reproduction instead.

| Optional environment variable | Default / effect |
| --- | --- |
| `HERMES_CURSOR_ACP_ARGS` | `acp`; arguments passed to the Cursor CLI |
| `HERMES_CURSOR_ACP_MODE` | `agent`; Cursor session mode |
| `HERMES_CURSOR_ACP_CWD` | `$HERMES_HOME/cache/cursor-acp-workspace`; keep this separate from your projects because the plugin rewrites its `.cursor/cli.json` |

Remove the plugin with `hermes plugins remove cursor-acp`.

## Contribute or report a problem

See [CONTRIBUTING.md](CONTRIBUTING.md) for local tests and pull requests.
Use [bug reports and feature requests](https://github.com/neerazz/hermes-cursor-acp/issues/new/choose) for non-sensitive issues.
Report vulnerabilities privately through [SECURITY.md](SECURITY.md). Licensed under [MIT](LICENSE).
