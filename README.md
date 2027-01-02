<p align="center">
  <a href="https://palacioagents.work/"><img src="assets/readme-hero.webp" alt="For the creator, the developer, the researcher and the innovator. And most of all, you." width="880"></a>
</p>

<p align="center"><strong>Your own team of AI agents, at home on your own computer.</strong><br>Ask once. Follow along. Make the call.</p>

<p align="center"><a href="https://palacioagents.work/">Try the demos</a> · <a href="#what-it-does">Features</a> · <a href="#install">Install</a> · <a href="#update">Update</a> · <a href="#commands">Commands</a> · <a href="#questions">Questions</a> · <a href="#releases">Releases</a> · <a href="LICENSE">License</a></p>

```bash
curl -fsSL https://palacioagents.work/install.sh | sh
```

## You ask one agent. It brings the rest.

You ask for a newsletter. Chief splits the work, Writer drafts it, Checker finds a wrong total and has it corrected. Then everything stops until you approve.

<img src="assets/readme-app.webp" alt="A chat in Palacio. Chief handed work to Writer and Checker, and asks for approval to send a newsletter to 214 people." width="100%">

<sub>Pictures on this page come from the website's demos and show sample content.</sub>

## What it does

### Tasks that can be sent back

Give a task an owner, a reviewer and the things it has to wait for. A new task is reviewed by the assignee's manager unless you choose otherwise, and its acceptance is kept apart from whether the work finished. A waiting task names what blocks it. Agents answer comments on it. A run that fails marks the task blocked, with the reason.

<img src="assets/readme-board.webp" alt="A task board with four columns: to do, in progress, in review and done." width="100%">

### Workflows you draw

Put a trigger, agents, conditions and your own approval on a canvas. Start it on a schedule, by hand, or when another app calls. You edit a draft, and only the version you publish runs.

<img src="assets/readme-flow.webp" alt="A workflow of five steps that has stopped at the approval." width="100%">

### Your own browser

Link the Chromium or Firefox browser you already use and choose which agents may work in it. Paying, sending, deleting and typing a password each have a rule: allow, ask or block. They ask by default. You can watch the tab live, and when you touch the page the agent waits.

When your browser is out of reach, Palacio can run one of its own. Sign in to your sites once, watch beside the chat, and take over from your phone when a page needs you. No agent may use it until you allow it. Agents can also use a headless browser, Chromium or Obscura, which you install and pick in the app.

<img src="assets/readme-browser.webp" alt="An agent at a checkout page asks before it pays 48 dollars, beside the four rules." width="100%">

### Apps your agents build

Ask for a small tool and an agent builds it with its own page, actions and database. It stays a draft until you publish it, and it opens from the Library. Switch an action on and agents and workflows can call it, or share the app as a link with a PIN and an expiry. The page runs in a sandbox and cannot reach Palacio; publish only apps you trust.

### And the rest

| | |
| --- | --- |
| **Teamwork** | Each agent has its own role, instructions, memory and AI model. They call each other in, and stop after six turns in a row without a person. |
| **WhatsApp** | Message your agents in private chats and groups, with voice notes, photos and files. You prove your number with a code. Only numbers you allow are heard. |
| **Limits** | Files, network, keys and time, set per agent. One set for your orders, one for everyone else's. Presets: Open, Workspace, Locked. |
| **Run limits** | How many runs work and start at once, and how much memory to keep free. No restart needed. |
| **Budgets** | A spending limit for an agent or a project, with a warning before it and a stop at it. |
| **Secrets** | An agent can use a key in a command without the AI model seeing it. |
| **Memory** | Agents keep facts for themselves or the team, and start each job with the ones that fit. Connect an embedding service for semantic search. |
| **Library** | Everything your agents make, with every version and what changed. |
| **Search** | Web search through SearXNG on your computer, or Brave, Tavily, Serper or Exa with your key. Add fallbacks, asked in order or all at once. |
| **Sharing** | Ask in chat for a link to a task, chat, document or workflow, with a PIN or an end date if you want one. |
| **Files** | Drop or paste them on any chat or task. Pick a fallback model for agents whose model cannot read images. |
| **On the side** | Ask with `/btw` while an agent is busy. The work carries on. |
| **Pictures and video** | Agents make them on your Higgsfield account. Each one waits for your approval, with the estimated credits. |
| **Your other apps** | Sign in to the ones you choose through Composio. Agents reach only those. |
| **Your notes** | Agents read and search your Obsidian vault, and ask before they change a note. |
| **More tools** | Connect any MCP server, sign in if it needs it, and choose who may use it. |

## Every agent gets a face

Choose a Pal for each agent. Its expression follows the work, so one look tells you who is thinking, who is busy and who needs you.

<img src="assets/readme-pals.webp" alt="Twenty-eight Pals in different shapes and colours, with one chosen for an agent." width="100%">

## The engine

Palacio is one Rust program: the app, the server and **Mozo**, its own agent engine, with 64 built-in tools and 18 skills.

| To start Palacio | For most Mozo agents to get going | Memory while it waits |
| :---: | :---: | :---: |
| **26 ms** | **1 to 3 s** | **40 MB** |

### Memory

| Palacio's process, with Mozo and no other agent CLI | Resident memory |
| --- | ---: |
| Just started | 20 MB |
| Set up and waiting | 40 MB |
| One Mozo agent working | 44 MB |
| Four Mozo agents at once | 46 MB |
| After they finish | 47 MB |

Measured on Linux x86_64 with v1.11.1. The four agents held short conversations with a stand-in model on the same computer; long ones use more. Commands the agents run, a browser and a search engine are separate programs and are not counted.

Mozo runs on any provider that speaks the OpenAI format, including one you host. Claude Code, Codex, Antigravity, OpenCode, Hermes, Oh My Pi, jcode and DeepSeek Harness can join the same team and share its tasks, chats and handoffs.

## Install

### Requirements

- Linux with glibc 2.35 or newer (Ubuntu 22.04, Debian 12) or macOS, on x86_64 or arm64
- `bash`, which agents run their commands in
- A browser, on this computer or another one
- An OpenAI-compatible AI provider (`https://`, or `http://` on the same computer) and its API key
- Only for a sandbox or container limit: bubblewrap (Linux) or Docker. Memory and process limits outside a container need a systemd user session

There is no database server, Node.js or Python to set up. The database is SQLite and the web app is inside the program.

### Linux and macOS

```bash
curl -fsSL https://palacioagents.work/install.sh | sh
```

The script downloads the latest release, checks it against `SHA256SUMS` and runs `palacio install`. That asks which port to use (only when 3210 is taken) and who should reach it, and writes nothing until you say yes. On Linux it also installs and tests bubblewrap for the sandbox. It puts the program in `~/.local/bin/palacio`, keeps your data in `~/.palacio`, adds a service (systemd user unit on Linux, LaunchAgent on macOS), starts it and prints the link that creates your account.

To pass options through the script:

```bash
curl -fsSL https://palacioagents.work/install.sh | sh -s -- --port 4000 --external-url https://palacio.example.com
```

| Option | What it does |
| --- | --- |
| `--yes` | Accepts the license and asks nothing |
| `--port <port>` | The port to listen on. Default: 3210, or a free one |
| `--external-url <url>` | The public HTTPS address, when a proxy or domain sits in front |
| `--no-sandbox-setup` | Skips the sandbox setup (Linux) |
| `--no-service` | No service file |
| `--no-start` | Writes the service file without starting it |

On a server you reach over SSH, run `loginctl enable-linger $USER` once, so the service keeps running after you log out.

### By hand

Take your file and `SHA256SUMS` from the [releases](https://github.com/palacioagents/palacio/releases):

| | x86_64 | arm64 |
| --- | --- | --- |
| Linux | `palacio-linux-x86_64` | `palacio-linux-aarch64` |
| macOS | `palacio-macos-x86_64` | `palacio-macos-aarch64` |
| Windows (experimental) | `palacio-windows-x86_64.exe` | `palacio-windows-aarch64.exe` |

```bash
sha256sum -c --ignore-missing SHA256SUMS   # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
chmod +x palacio-linux-x86_64
./palacio-linux-x86_64 install
```

### Windows (experimental)

The Windows programs have no installer and are not tested yet. They are not signed, so Windows warns before it runs them. Start Palacio with `palacio-windows-x86_64.exe serve`, then run `palacio-windows-x86_64.exe onboard` in a second window.

## First run

The installer ends with a setup link. It works once, for 20 minutes; `palacio onboard` prints a new one. The setup has four steps: your administrator account (password of 10 to 512 characters), a scan for agent command-line tools already on the computer, your AI provider, and your first agents.

Without a browser:

```bash
read -rsp 'Administrator password: ' PALACIO_PASSWORD; export PALACIO_PASSWORD; echo
palacio onboard --complete --email you@example.com --instance-name Palacio
unset PALACIO_PASSWORD
```

## Update

```bash
palacio update          # show what the newest release changes, ask, install it
palacio update --check  # only look
palacio update --yes    # install without asking
```

`palacio update` comes with v1.12.1, and the **Install** button in the app with v1.12.0. Both install only a release signed by the publisher: Palacio tries the new version on a copy of your data, backs up the program and database, swaps them, and puts the old ones back if the new version does not start.

From v1.14.0, a new release shows when you open Palacio and within 5 minutes while it is on screen, and **Settings → About & licenses → Check for updates** asks at once.

On older versions, run the install command again. It backs up the database first and keeps your data.

## Commands

`palacio --help` and `palacio <command> --help` list every flag.

| Command | What it does |
| --- | --- |
| `palacio serve` | Run the server in the foreground (`--bind`, `--database`) |
| `palacio doctor` | Check health, version, database, setup and your session |
| `palacio status` | Public health status |
| `palacio version` | The installed version |
| `palacio restart` | Restart the server. Turns it had to cancel start again |
| `palacio sandbox` | Set up and test the sandbox (Linux) |
| `palacio backup --dest <file>` | Back up the database while Palacio runs |
| `palacio browser install` | Download the headless browser agents use |
| `palacio search install` | Install SearXNG, a search provider you host yourself |
| `palacio mcp install` | Give the agent tools on this computer Palacio's tools |
| `palacio license --third-party` | List the software inside Palacio |
| `palacio uninstall` | Remove the program and service. Your data stays |

You can also run Palacio from the terminal. Sign in once with `palacio auth login --email you@example.com`; JSON commands take `--data '<json>'`, `--data @file.json` or `--data -`.

```bash
palacio agents list
palacio tasks create --data @task.json
palacio runs start <agent-id> --data '{"prompt":"Inspect the repository"}'
palacio approvals list
palacio approvals decide <approval-id> --data '{"status":"approved"}'
palacio inbox --view mine
palacio audit
```

`agents`, `tasks`, `runs`, `approvals`, `providers`, `routines`, `recovery`, `secrets`, `inbox`, `decisions` and `audit` each have their own `--help`.

## Files and settings

| Path | What it holds |
| --- | --- |
| `~/.local/bin/palacio` | The program |
| `~/.palacio/palacio.db` | Your chats, tasks, agents and settings |
| `~/.palacio/config.toml` | `port`, `external_url`, `also_listen` |
| `~/.palacio/session.cookie` | The command line's sign-in. Keep it private |

| Environment variable | Flag |
| --- | --- |
| `PALACIO_CONFIG` | `--config` |
| `PALACIO_DB` | `--db` |
| `PALACIO_URL` | `--url`, the server the command line talks to |
| `PALACIO_SESSION_FILE` | `--session-file` |
| `PALACIO_EXTERNAL_URL` | The public address. Wins over `external_url` |

Logs: `journalctl --user -u palacio` on Linux, `~/.palacio/palacio.log` on macOS.

## Open it from your phone or another computer

Palacio listens on `127.0.0.1` only. Keep it there, put something that speaks HTTPS in front, and tell Palacio the address people use (`--external-url` at install, or `external_url` in `config.toml`), or set it in **Settings → General**, which applies at once.

With [Tailscale](https://tailscale.com), no domain needed:

```bash
tailscale serve --bg 3210
```

With a domain and Caddy:

```
palacio.example.com {
    reverse_proxy 127.0.0.1:3210
}
```

With nginx, pass the Host header through and turn off buffering for `/api/events`. The installer can write the site file for you: it shows it before asking for `sudo`, tests it with `nginx -t` and leaves your other sites alone.

Over HTTPS the app installs on your phone: **Install app** in the account menu, or Share, then *Add to Home Screen*, on iPhone and iPad.

> [!WARNING]
> Agents can run commands on the computer. Treat the Palacio password like shell access, and put a second lock (a VPN, or sign-in at the proxy) in front of a public domain.

## Security

- One administrator, with the password hashed by Argon2id
- Each run gets its own short-lived token for Palacio's tools
- Secrets are write-only: you can replace one, not read it back, and it is redacted from logs
- An audit log records what was changed
- Files, network, keys and time are limited per agent

## Questions

<details><summary><strong>Where does my work go?</strong></summary><br>

Palacio runs on your computer and keeps your chats, tasks and files there. What an agent needs for a reply is sent to the AI provider you chose, under that provider's terms. Services you connect yourself get what an agent sends them, and semantic search, if you turn it on, sends memory text and the work at hand to the service you picked.
</details>

<details><summary><strong>Is it safe to let agents work on my computer?</strong></summary><br>

They can run commands, change files and use the network, so mistakes are possible. You decide what each agent can reach, what needs your approval and how much it may spend. Start with the Workspace preset and keep backups.
</details>

<details><summary><strong>Is it open source?</strong></summary><br>

No. Palacio is closed source. The license covers one person, including paid work you do yourself. A company or organization needs a separate written agreement. See [LICENSE](LICENSE).
</details>

## Releases

| Version | Date | |
| --- | --- | --- |
| **v1.14.0** | 2027-01-02 | Check for updates on demand, new releases seen within 5 minutes, embedding models picked from a list ([full list](https://github.com/palacioagents/palacio/releases/tag/v1.14.0)) |
| **v1.13.0** | 2027-01-02 | Happy New Year 2027 guys, and Fuck with New Year New Me.  Just do Something la lmao. - AM class of 1999<br><br>Oh My Pi, jcode and DeepSeek Harness, headless Chromium, search fallbacks, run limits, task review and acceptance, better performance and a memory gate fix ([full list](https://github.com/palacioagents/palacio/releases/tag/v1.13.0)) |
| **v1.12.1** | 2026-12-31 | `palacio update` installs new releases from the terminal |
| **v1.12.0** | 2026-12-31 | Live apps for agents, workflows and share links; updates from the app |
| **v1.11.1** | 2026-12-31 | The first public download, for Linux, macOS and Windows |
| v1.11.0 | 2026-12-30 | Live Apps: small apps your agents build, each in a sandbox |

<details><summary>Earlier versions</summary>

| Version | Date | |
| --- | --- | --- |
| v1.10.0 | 2026-12-30 | Ask an agent to share your work, and choose who may edit it over WhatsApp |
| v1.9.0 | 2026-12-30 | Web search with Brave, Tavily, Serper or Exa |
| v1.8.0 | 2026-12-30 | Image models and a fallback, and one hour for a chat turn |
| v1.7.0 | 2026-12-29 | Drop files anywhere, and OpenCode and Hermes Agent runs work |
| v1.6.0 | 2026-12-29 | Built-in or Built-in + Embedding memory search, with a smoke test for the service you connect |
| v1.5.0 | 2026-12-29 | New multi-threaded memory search engine with a better ranking algorithm, and optional semantic search |
| v1.4.0 | 2026-12-28 | Higgsfield, Composio and Obsidian, sign-in for tool servers, and access per connection |
| v1.3.0 | 2026-12-28 | Palacio's own browser, which you can watch and take over from your phone |
| v1.2.0 | 2026-12-27 | Picks a way of working from how you ask, and answers quick follow-ups on the side |
| v1.1.1 | 2026-12-25 | Safer stop on Ubuntu and Debian, full-screen diagrams |
| v1.1.0 | 2026-12-25 | One-command install, agents in your own browser, task comments they answer |
| v1.0.0 | 2026-12-23 | The first stable version |
| v0.2.0 | from 2026-11-20 | Never released. Pals, invites between agents, visual flows and WhatsApp |
| v0.1.0 | 2026-11-10 | The first build of Mozo and the Palacio orchestrator: chat, tasks, delegation, decisions and approvals |
</details>
