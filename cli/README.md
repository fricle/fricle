# frc

`frc` is Fricle’s command-line tool. Use it to manage your devices from a terminal: open terminal sessions, transfer files, capture the screen, and automate Fricle Host tasks.

- [Install](#install)
- [What you can do with frc](#what-you-can-do-with-frc)
- [Commands by area](#commands-by-area)
- [MCP and the Fricle skill](#mcp-and-the-fricle-skill)
- [All commands](#all-commands)

## Install

The Fricle desktop app also installs Fricle Host, which runs in the background and lets your other devices connect to this computer when you allow remote access, and `frc`. [Download Fricle](https://fricle.com/en/download/).

### Fricle Host and frc only

For a device you reach from your other devices, such as a server, install only Fricle Host and `frc`. Run this on the device you want to set up.

macOS and Linux:

```sh
curl -fsSL https://dl.fricle.com/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://dl.fricle.com/install.ps1 | iex
```

- If “Windows protected your PC” appears, click **More info**, then **Run anyway**.
- If Smart App Control blocks it, see [If Windows blocks Fricle](https://fricle.com/docs/install/).

On Linux, add `--app` to install the desktop app too:

```sh
curl -fsSL https://dl.fricle.com/install.sh | sh -s -- --app
```

Open a new terminal window afterwards so the updated PATH is picked up. If the installer asks you to create a master account, enter an account name and password. You can use this account when signing in to the device from another device.

### Install over SSH

On a device where Fricle is already installed, run the following command. Replace `ssh-user` and `server.example.com` with the SSH username and address of the target Mac or Linux device, and `fricle-admin` with the master account name to use on that device. To authenticate with a private key, add `--key` followed by the key file path.

```sh
frc devices add-ssh ssh-user@server.example.com -u fricle-admin
```

When the command prints `Done`, it has installed Fricle Host, added the device and signed in.

### Check the installation

```sh
command -v frc
frc paths
frc status
```

`frc paths` shows the installation paths for the current profile. Check that the output of `frc status` includes `"state": "ready"`.

### Get help

Run `frc --help` for the command list and `frc <command> --help` for the options and arguments of a command. Help is available without a running Fricle Host.

```sh
frc --help
frc pty --help
frc pty list --help
```

## What you can do with frc

| Area | What you can do | Command |
| --- | --- | --- |
| [Devices](#devices) | Register devices and manage their names and aliases. | `frc devices` |
| [Terminal](#terminal) | Open terminal sessions on a device, read their screens, and send input. | `frc pty` |
| [File transfer](#file-transfer) | Copy files between devices and follow or cancel transfers. | `frc transfer` |
| [Remote desktop](#remote-desktop) | Check displays, run remote desktop sessions, and save a screenshot as PNG. | `frc rds` |
| [Clipboard](#clipboard) | Read and copy the clipboard, and use clipboard history. | `frc clipboard` |
| [Events](#events) | Publish events, subscribe to topics, and read past events. | `frc events` |
| [Schedule](#schedule) | Add, run, and review scheduled actions. | `frc schedule` |
| [Search](#search) | Search files and replace text in the results. | `frc search` |
| [MCP](#mcp-and-the-fricle-skill) | Serve Fricle Host tools to an MCP client and install the Fricle skill for your agent. | `frc mcp`, `frc skill` |

## Commands by area

Replace placeholders such as `<id>` with your own values. Square brackets mark optional arguments. Run `frc <command> --help` for every option.

### Devices

Device registration and names. List the devices registered on this Fricle Host:

```sh
frc devices list
```

```text
frc devices add
frc devices add-alias
frc devices add-ssh
frc devices connect-info
frc devices drop-alias
frc devices list
frc devices remove
frc devices rename
frc devices resolve
frc devices set-default
```

### Terminal

Terminal sessions. List the sessions, then read one or send it input:

```sh
frc pty list
```

```text
frc pty new [group] [cols rows] [--grace milliseconds|infinite] [--terminal-profile id] [--shell path] [--arg value] [--cwd path] [--env key=value] [--unset-env key] [--scope elevated]
frc pty list [--all]
frc pty read <id> [--json] [--wait-ms N] [--scrollback N] [--offset N] [--limit N]
frc pty screen <id> [--text] [--json] [--wait-ms N] [--scrollback N] [--offset N] [--limit N]
frc pty send <id> [--take-control | --submit] [--submit-delay milliseconds] [--escapes] <text…>
frc pty keys <id> [--take-control] <key…>
frc pty capture <id> [--out path] [--format png|jpeg|webp] [--quality N] [--scale N] [--include-text] [--scrollback N] [--wait-ms N] [--json]
frc pty attach <id> [--take-control] [--temporary]
frc pty detach <id>
frc pty rename <id> <name>
frc pty resize <id> <cols> <rows>
frc pty kill <id> [--force]
frc pty remove <id> [--force]
frc pty restore <id>
frc pty watch [--id terminal] [--count N] [--timeout-ms N]
frc pty profiles
frc pty status
frc pty agent-hooks [status|install|uninstall] [claude|codex]
```

Terminal groups and scopes: `frc pty group list|new|remove|rename`, `frc pty scope list|new|rename`, `frc pty move <id> <group>`.

### File transfer

File transfers between devices:

```text
frc transfer <from> <to>
frc transfer list
frc transfer watch
frc transfer wait
frc transfer cancel
frc transfer conflicts
frc transfer resolve
frc transfer get
frc transfer ls
frc transfer submit
frc transfer tasks
```

### Remote desktop

Remote desktop and screen capture. `frc rds capture` saves a PNG from the device where you run the command:

```sh
frc rds capture --out screen.png
```

```text
frc rds capture --out <file.png> [--display <id>] [--rect <x,y,w,h>]
frc rds displays
frc rds permissions
frc rds request-access
frc rds start <name> [display]
frc rds stop
frc rds status
frc rds statistics
frc rds retarget display [id]
frc rds retarget front
frc rds retarget window <id> <pid> <start-id>
frc rds watch [--seconds n] [--path auto|line|direct] [--input-every ms] [--size WxH]
```

### Clipboard

Clipboard and clipboard history:

```text
frc clipboard get
frc clipboard read
frc clipboard copy
frc clipboard clear
frc clipboard formats
frc clipboard history
frc clipboard remove-history
frc clipboard restore
frc clipboard watch
frc clipboard connect
```

### Events

Events and subscriptions:

```text
frc events publish
frc events subscribe
frc events read
frc events topics
frc events log
frc events entry
frc events record
frc events relay add
frc events relay list
frc events relay remove
```

### Schedule

Scheduled actions:

```text
frc schedule add
frc schedule list
frc schedule run
frc schedule runs
frc schedule enable
frc schedule disable
frc schedule remove
```

### Search

File search and replace:

```text
frc search start
frc search fetch
frc search list
frc search cancel
frc search replace
```

## MCP and the Fricle skill

Use the running Fricle app’s HTTP MCP server for browser tabs, their page content, and app commands. Use `frc mcp`, which serves Fricle Host tools over standard input and output, with an MCP client when you only need Fricle Host tasks such as files, terminals, or processes. Run `frc info --json` to inspect the Fricle Host MCP catalog.

### Connect Claude Code or Codex to the Fricle browser

In Fricle, check **Settings** → **AI features** → **Model Context Protocol** → **MCP Server**. The default address is `http://127.0.0.1:47821/mcp`.

```sh
# Claude Code
claude mcp add --transport http fricle http://127.0.0.1:47821/mcp

# Codex
codex mcp add fricle --url http://127.0.0.1:47821/mcp
codex mcp login fricle
```

In Claude Code, run `/mcp`, choose **fricle**, and follow the authentication prompts. See [Connect an MCP client](https://fricle.com/docs/mcp/) for the authorization steps.

### Install the Fricle skill

The Fricle skill gives a coding agent instructions for using Fricle. Install it for the agent on the device that runs the agent.

```sh
frc skill status
frc skill install --folder .claude/skills   # Claude Code
frc skill install --folder .agents/skills   # Codex
frc skill update
```

Check that `frc skill status` reports `current` for the folder. The installed file is `fricle/SKILL.md` inside that folder.

## All commands

The [frc command reference](https://fricle.com/docs/frc/) lists every command. Other groups cover Fricle Host administration (`frc host`), accounts and access tokens (`frc account`, `frc token`), relay servers (`frc relay`), Git (`frc git`), media conversion (`frc media`), processes (`frc process`), and Fricle AI (`frc agent`).
