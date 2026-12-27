# Gemini Safety Net

[![Version](https://img.shields.io/github/v/tag/kenryu42/cc-safety-net?label=cc-safety-net&color=blue)](https://github.com/kenryu42/cc-safety-net)
[![License: MIT](https://img.shields.io/badge/License-MIT-red.svg)](https://opensource.org/licenses/MIT)

<div align="center">

[![Gemini Safety Net](./.github/assets/gemini-safety-net.png)](https://github.com/kenryu42/cc-safety-net)

</div>

Gemini Safety Net is the Gemini CLI extension for [CC Safety Net](https://github.com/kenryu42/cc-safety-net). It blocks destructive commands such as `git reset --hard`, `git push --force` and `rm -rf ~/`, and access to secrets such as SSH keys and `.env` files, before the tool call runs.

> [!IMPORTANT]
> **Not using Gemini CLI?** This extension is built and tested for Gemini CLI only. For any other coding agent, install CC Safety Net directly:
>
> | Coding agent | Install |
> | :--- | :--- |
> | **Qwen Code** | `npx -y cc-safety-net@latest install --qwen-code` ([guide](https://ccsafetynet.com/docs/installation/qwen-code)) |
> | **Antigravity CLI** | `npx -y cc-safety-net@latest install --agy-cli` ([guide](https://ccsafetynet.com/docs/installation/antigravity-cli)) |
> | Claude Code, Codex, Cursor, VS Code, GitHub Copilot CLI and more | [All supported coding agents](https://github.com/kenryu42/cc-safety-net#supported-coding-agents) |
>
> Google moved free, Google AI Pro and Google AI Ultra users from Gemini CLI to Antigravity CLI on June 18, 2026. If that is you, use the Antigravity CLI install above.

## Install

You need Node.js 22 or higher.

```bash
npx -y cc-safety-net@latest install --gemini-cli
```

Or install the extension with Gemini CLI itself:

```bash
gemini extensions install https://github.com/kenryu42/gemini-safety-net
```

Restart Gemini CLI, then check that protection is working:

```bash
npx -y cc-safety-net@latest doctor
```

## What it does

The extension adds one hook on Gemini CLI's `BeforeTool` event. The hook runs CC Safety Net, which parses what a command does. Wrapping the command in `bash -c` or reordering flags does not hide it.

- **Blocks destructive commands.** See [Blocked commands](https://ccsafetynet.com/docs/reference/blocked-commands).
- **Blocks secret access** from the shell and from Gemini CLI's file tools. See [Secret protection](https://ccsafetynet.com/docs/reference/secret-protection).
- **Adds the `/cc-safety-net` command**, which helps you write your own blocking rules. See [Official rulebooks](https://ccsafetynet.com/docs/configuration/rulebooks).

It is not a sandbox: it does not contain processes, set filesystem permissions, or watch network egress.

## Documentation

- [Gemini CLI installation, failure behavior and troubleshooting](https://ccsafetynet.com/docs/installation/gemini-cli)
- [Full documentation](https://ccsafetynet.com/docs)

The analyzer, rules, issues and releases live in [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net). Report bugs there.

## Uninstall

```bash
npx -y cc-safety-net@latest uninstall --gemini-cli
```

## License

MIT
