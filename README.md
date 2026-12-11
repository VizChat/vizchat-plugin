# VizChat plugin

Skills that teach your coding agent to work with [VizChat](https://vizchat.ai): turn ideas, documents and data into
narrated storyboards, dashboards and custom visual widgets.

- **vizchat-basics** — workspaces, documents, boards, widgets and publishing; how to work locally with the `vizchat` CLI.
- **vizchat-board** — create and edit storyboards (`.stb`) and dashboards (`.dsb`).
- **vizchat-widget** — develop custom widgets.

The plugin contains only skills, slash commands (`/vizchat:update` and `/vizchat:publish`) and hooks. It works through the `vizchat` CLI on
your machine — it does not connect to VizChat by itself.

## Before you start

```sh
npm install -g vizchat   # or install the VizChat desktop app, which includes it
vizchat auth login
```

## Install

| Agent       | How                                                                                                                                                                                                                   |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code | `/plugin marketplace add VizChat/vizchat-plugin`, then `/plugin install vizchat@vizchat-plugin`                                                                                                                                     |
| Codex       | `codex plugin marketplace add VizChat/vizchat-plugin`, then install **vizchat** from `/plugins` (review and trust its hooks in `/hooks`). `vizchat` talks to the VizChat desktop app and the server, which Codex's default sandbox blocks: when Codex asks to run a `vizchat` command outside the sandbox, approve it, and choose not to be asked again for `vizchat` commands if Codex offers that. VizChat workspace folders are not git repositories, so Codex opens them read-only without asking whether to trust them and turns these requests down: switch to **Auto** in `/permissions`, or start Codex there with `codex -a on-request -s workspace-write` |
| Kimi Code   | `/plugins install https://github.com/VizChat/vizchat-plugin`, then `/reload`                                                                                                                                                        |
| Cursor      | Clone this repository into `~/.cursor/plugins/local/vizchat/` and run **Reload Window**                                                                                                                               |
| OpenCode    | Clone this repository and add its `skills` folder to `skills` in `opencode.json` (for example `"skills": ["~/vizchat-plugin/skills"]`); copy `commands/*.md` into `~/.config/opencode/command/` for the slash commands |

## Keep it up to date

New versions of the skills follow new versions of the `vizchat` CLI, so update the plugin when you update the CLI.

- **Claude Code** does not auto-update plugins from third-party marketplaces by default. Turn it on once: run `/plugin`,
  open **Marketplaces**, select **vizchat-plugin** and enable auto-update. To update by hand instead, run
  `/plugin marketplace update vizchat-plugin`, then `/reload-plugins`.
- **Cursor** and **OpenCode**: `git pull` in the folder you cloned.
- **Codex** and **Kimi Code**: update **vizchat** from `/plugins`.

## Hooks (Claude Code and Codex)

- **SessionStart** — with the `vizchat` CLI installed, tells the agent to use it and to run `vizchat doctor` to check
  the account and the current folder; without it, prints a one-line install hint. In a VizChat workspace it also says which
  workspace this folder is (its id) and to load the vizchat-basics skill.
- **PreToolUse** — when the `vizchat` CLI is installed and signed in, declines the VizChat cloud connector's tools so
  the agent works on your local copy instead.

On Windows the hooks run with Git Bash ([Git for Windows](https://gitforwindows.org/)); without it the skills still work,
only the hooks are skipped.

## About this repository

This repository is generated from the VizChat source; please don't send pull requests that edit these files directly.
Report problems and suggestions in [issues](https://github.com/VizChat/vizchat-plugin/issues).

Licensed under the Apache License 2.0 (see `LICENSE` and `NOTICE`). The license covers the files in this repository,
not the VizChat service.
