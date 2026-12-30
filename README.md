<p align="center">
  <a href="https://palacioagents.work/"><img src="assets/readme-hero.webp" alt="For the creator, the developer, the researcher and the innovator. And most of all, you." width="880"></a>
</p>

<p align="center"><strong>Your own team of AI agents, at home on your own computer.</strong><br>Ask once. Follow along. Make the call.</p>

<p align="center"><a href="https://palacioagents.work/">Try the demos</a> · <a href="#what-it-does">Features</a> · <a href="#install">Install</a> · <a href="#questions">Questions</a> · <a href="#releases">Releases</a> · <a href="LICENSE">License</a></p>

> [!IMPORTANT]
> **Early Access BETA.** You can install and use Palacio today, but things may change or break between versions. Keep backups, and report problems in [Issues](https://github.com/palacioagents/palacio/issues).

```bash
curl -fsSL https://palacioagents.work/install.sh | sh
```

## You ask one agent. It brings the rest.

You ask for a newsletter. Chief splits the work, Writer drafts it, Checker finds a wrong total and has it corrected. Then everything stops until you approve.

<img src="assets/readme-app.webp" alt="A chat in Palacio. Chief handed work to Writer and Checker, and asks for approval to send a newsletter to 214 people." width="100%">

<sub>Pictures on this page come from the website's demos and show sample content.</sub>

## What it does

### Tasks that can be sent back

Give a task an owner, a reviewer and the things it has to wait for. Agents answer comments on it. A run that fails marks the task blocked, with the reason.

<img src="assets/readme-board.webp" alt="A task board with four columns: to do, in progress, in review and done." width="100%">

### Workflows you draw

Put a trigger, agents, conditions and your own approval on a canvas. Start it on a schedule, by hand, or when another app calls. You edit a draft, and only the version you publish runs.

<img src="assets/readme-flow.webp" alt="A workflow of five steps that has stopped at the approval." width="100%">

### Your own browser

Link the Chromium or Firefox browser you already use and choose which agents may work in it. Paying, sending, deleting and typing a password each have a rule: allow, ask or block. They ask by default. You can watch the tab live, and when you touch the page the agent waits.

When your browser is out of reach, Palacio can run one of its own. Sign in to your sites once, watch beside the chat, and take over from your phone when a page needs you. No agent may use it until you allow it.

<img src="assets/readme-browser.webp" alt="An agent at a checkout page asks before it pays 48 dollars, beside the four rules." width="100%">

### And the rest

| | |
| --- | --- |
| **Teamwork** | Each agent has its own role, instructions, memory and AI model. They call each other in, and stop after six turns in a row without a person. |
| **WhatsApp** | Message your agents in private chats and groups, with voice notes, photos and files. You prove your number with a code. Only numbers you allow are heard. |
| **Limits** | Files, network, keys and time, set per agent. One set for your orders, one for everyone else's. Presets: Open, Workspace, Locked. |
| **Budgets** | A spending limit for an agent or a project, with a warning before it and a stop at it. |
| **Secrets** | An agent can use a key in a command without the AI model seeing it. |
| **Memory** | Agents keep facts for themselves or the team, and start each job with the ones that fit. Connect an embedding service for semantic search. |
| **Library** | Everything your agents make, with every version and what changed. |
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
| **26 ms** | **1 to 3 s** | **50 MB** |

Mozo runs on any provider that speaks the OpenAI format, including one you host. Claude Code, Codex, Antigravity, OpenCode and Hermes can join the same team and share its tasks, chats and handoffs.

## Install

### Linux and macOS

```bash
curl -fsSL https://palacioagents.work/install.sh | sh
```

The script downloads the latest release, checks it against `SHA256SUMS` and runs `palacio install`, which asks before it changes anything and ends with the link that creates your account. `palacio onboard` prints a new link; it works once, for 20 minutes. `palacio uninstall` removes Palacio and keeps your data. Running the command again updates it.

| | x86_64 | arm64 |
| --- | --- | --- |
| Linux (glibc 2.35 or newer: Ubuntu 22.04, Debian 12) | `palacio-linux-x86_64` | `palacio-linux-aarch64` |
| macOS | `palacio-macos-x86_64` | `palacio-macos-aarch64` |
| Windows (experimental) | `palacio-windows-x86_64.exe` | `palacio-windows-aarch64.exe` |

To do it by hand, take your file and `SHA256SUMS` from the [releases](https://github.com/palacioagents/palacio/releases):

```bash
sha256sum -c --ignore-missing SHA256SUMS   # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
chmod +x palacio-linux-x86_64
./palacio-linux-x86_64 install
```

Agents run their commands in `bash`. A sandbox on Linux also needs bubblewrap or Docker.

### Windows (experimental)

The Windows programs have no installer and are not tested yet. They are not signed, so Windows warns before it runs them. Start Palacio with `palacio-windows-x86_64.exe serve`, then run `palacio-windows-x86_64.exe onboard` in a second window.

## Questions

<details><summary><strong>Where does my work go?</strong></summary><br>

Palacio runs on your computer and keeps your chats, tasks and files there. What an agent needs for a reply is sent to the AI provider you chose, under that provider's terms. Services you connect yourself get what an agent sends them, and semantic search, if you turn it on, sends memory text and the work at hand to the service you picked.
</details>

<details><summary><strong>Is it safe to let agents work on my computer?</strong></summary><br>

They can run commands, change files and use the network, so mistakes are possible. You decide what each agent can reach, what needs your approval and how much it may spend. Start with the Workspace preset and keep backups.
</details>

<details><summary><strong>What does Early Access BETA mean?</strong></summary><br>

You can install it and use it today, but things may change or break between versions. Keep backups of your work.
</details>

<details><summary><strong>Is it open source?</strong></summary><br>

No. Palacio is closed source. The license covers one person, including paid work you do yourself. A company or organization needs a separate written agreement. See [LICENSE](LICENSE).
</details>

## Releases

| Version | Date | |
| --- | --- | --- |
| **v1.11.1** | 2026-12-31 | Early Access BETA: the first public download |
| v1.11.0 | 2026-12-30 | Live Apps: small apps your agents build, each in a sandbox |
| v1.10.0 | 2026-12-30 | Ask an agent to share your work, and choose who may edit it over WhatsApp |
| v1.9.0 | 2026-12-30 | Web search with Brave, Tavily, Serper or Exa |

<details><summary>Earlier versions</summary>

| Version | Date | |
| --- | --- | --- |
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
