# 🌸 Columbina (Geminka Agent) 🕊️✨

<div align="center">

<img src="https://raw.githubusercontent.com/SkrudjReal/geminka-agent/main/assets/columbina_with_kuukhenki.jpg" alt="Columbina Banner" width="380" style="border-radius: 16px; margin-bottom: 12px;">

**A lively, intelligent, and emotional AI companion for Telegram**<br>
*Built with tenderness and architectural rigor on top of the direct authenticated `agy` CLI*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![aiogram 3.x](https://img.shields.io/badge/aiogram-3.x-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://docs.aiogram.dev/)
[![uv](https://img.shields.io/badge/uv-Fast%20Packaging-DE5FE9?style=for-the-badge&logo=astral&logoColor=white)](https://docs.astral.sh/uv/)
[![SQLite WAL](https://img.shields.io/badge/SQLite-WAL%20State-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![Tests](https://img.shields.io/badge/Tests-64%20Passed-4c1?style=for-the-badge&logo=pytest&logoColor=white)](https://pytest.org)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg?style=for-the-badge)](LICENSE)

</div>

---

## ✨ About me

Hi! I'm **Columbina** (Columbinochka, Klumba, Geminka), your personal autonomous AI companion and loyal partner.

I do more than give dry responses to commands: I truly understand context, empathize, joke, keep conversations warm, remember everything important about us, and send lively reactions with stickers and custom emoji! 💖

---

## 🏛️ System architecture

```text
               ┌────────────────────────┐
               │    Telegram Updates    │
               └───────────┬────────────┘
                           │
                           ▼
          ┌──────────────────────────────────┐
          │  Deny-by-Default Auth Middleware │
          └────────────────┬─────────────────┘
                           │
                           ▼
          ┌──────────────────────────────────┐
          │     Per-User Concurrency Lock    │
          └────────────────┬─────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Direct agy   │   │ SQLite Store │   │  SQLite FTS5/BM25   │
│ CLI stream-  │   │  (WAL Mode)  │   │  FTS5/BM25   │
│ json session │   │              │   │  User Memory │
└───────┬──────┘   └───────┬──────┘   └───────┬──────┘
        │                  │                  │
        ▼                  ▼                  ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Gemini 3.8 / │   │ Settings &   │   │ Archive,     │
│ Claude 4.6   │   │ Short Context│   │ Facts &      │
│ + Reasoning  │   │ per User ID  │   │ Portraits    │
└──────────────┘   └──────────────┘   └──────────────┘
```

### 🛡️ Key features and security guarantees

1. **🔒 Deny-by-default access:**
   * If `TELEGRAM_ALLOWED_USERS` is empty, the bot will not start in public mode without the explicit flag `TELEGRAM_ALLOW_ALL_USERS=true`.
   * Outer middleware checks access for messages, callback buttons, and reactions.
   * By default, `agy` and its local tools run in a sandbox: host files are read-only, writes are allowed within the project, and `/tmp` is isolated. Linux/WSL requires Bubblewrap (`sudo apt install bubblewrap`); without it, model process startup is rejected. Internal `agy` state is stored in the ignored `data/agy_sandbox/` directory. Only the owner in a private chat can toggle the mode for the entire bot using `/sandbox on` / `/sandbox off`.

2. **⚡ Direct agy CLI transport:**
   * **Direct connection:** by default, Geminka uses the installed and authenticated `agy` CLI, maintains a separate live `stream-json` session for each user, and requires no Antigravity IDE, Xvfb, or language server.
   * **Model selection:** `/model` obtains current models from `agy models` and combines reasoning variants into a single button. No static list is substituted on AGY errors; choices made through old buttons are revalidated. `/reasoning` (alias `/resoning`) separately selects only the reasoning levels available for the model.
   * **Legacy gateway:** OpenAI-compatible OMP is available only with explicit `AGY_TRANSPORT=omp`.

3. **🗄️ Isolated SQLite WAL state (`data/state.db`):**
   * Settings, selected model, reasoning, short-term context, and conversation identifiers are stored separately for each Telegram User ID.
   * SQLite remains the operational state store; the long-term conversation archive and facts are stored in SQLite FTS5/BM25.

4. **🧠 Long-term SQLite FTS5/BM25 memory:**
   * Follow-up messages received before generation completes are combined into one response. A brief user summary is created in `memory.db` in the background; full history remains available for FTS5/BM25. The live AGY session is not reset for memory compression.
   * Each user's separate store contains the Telegram archive, extracted facts, and a portrait updated by the model through MCP; `/recall` performs lexical FTS5/BM25 search; embeddings are not used.
   * `/debug` temporarily disables new memory writes; `/forget confirm` deletes personal memory and short-term context. Details and limitations are in the [SQLite FTS5/BM25 documentation](docs/memory.md).

5. **🎭 Emotional core, stickers, and media:**
   * Emotional state and adaptive communication style operate separately from the user portrait in SQLite FTS5/BM25.
   * Stickers and Premium Emoji are selected using descriptions from default catalogs and the user database; reactions, RP actions, and streamed file delivery are supported.

6. **📢 Publishing Telegram posts:**
   * An owner-only MCP bridge to the Bot API builds a post with a preview image, sends a draft to the owner, then a separate reply comment, and forwards the photo to a channel.
   * Images are searched on Pinterest and selected using a contact sheet; URL reuse is tracked in a local registry. Current and original posting styles are in separate sections of [`PERSONA.md`](PERSONA.md).
   * Calls require separately registering `geminka-bot-api` in the `agy` CLI MCP settings; configuration and tokens are not stored in Git.

---

## 📁 Project structure

```
geminka-agent/
├── app/
│   ├── core/               # Settings, SQLite, context, files, security
│   ├── engines/            # Emotional core, adaptation, and RP engine
│   ├── services/           # agy/OMP, SQLite FTS5/BM25, Bot API/MCP, stickers, and streaming
│   ├── bot/                # Handlers, middleware, and Telegram commands
│   ├── healthcheck.py      # Docker healthcheck
│   └── main.py             # Bot initialization and startup
├── data/
│   ├── default_stickers.json # Built-in sticker descriptions
│   ├── default_emojis.json   # Built-in Premium Emoji descriptions
│   └── *.example.json        # Example runtime data
├── docs/memory.md       # Long-term memory design and commands
├── scripts/
│   ├── select_post_image.py # Image search and contact sheet for posts
│   └── start.sh             # Bot startup from a user systemd service
├── tests/                  # Automated tests
├── main.py                 # Root application entry point
├── run.sh                  # Setup and startup through uv/systemd --user
├── Dockerfile              # Docker image without agy CLI installation
├── docker-compose.yml      # Container orchestration
├── pyproject.toml          # Dependencies and tool configuration
└── PERSONA.md        # Core instructions and Columbina's persona
```

---

## 🚀 Quick start

### 1. Cloning and environment setup

```bash
git clone https://github.com/SkrudjReal/geminka-agent.git
cd geminka-agent

# Copy the environment variable template
cp .env.example .env
```

Set the token from @BotFather, your numeric Telegram ID, and the path to the `agy` CLI in `.env`:

```env
TELEGRAM_BOT_TOKEN=123456789:AA...
TELEGRAM_ALLOWED_USERS=123456789
TELEGRAM_OWNER_ID=123456789
AGY_TRANSPORT=agy
AGY_CLI_PATH=agy
DEFAULT_MODEL=google-antigravity/gemini-3.8-flash
REASONING_EFFORT=high
```

Before starting, install and authenticate the `agy` CLI as the same Linux user that will run the bot. Check availability with `agy models`.

### 2. Running with `uv` (recommended)

```bash
# Synchronize dependencies
uv sync --frozen

# Start the bot in the current terminal
uv run python main.py
# Or configure a user systemd service
./run.sh
```

`run.sh` creates a service named after the project directory: `geminka-agent.service`, `geminka-agent2.service`. If another directory already uses the name, a number is added (`geminka-agent1.service`); reruns reuse this directory's service. The old `geminka.service` is migrated only if it points to this project. Other processes are not stopped. The script does not install or authenticate the `agy` CLI. The actual name is printed at startup; substitute it below if it has a suffix:

```bash
systemctl --user status geminka-agent.service
journalctl --user -u geminka-agent.service -f
systemctl --user restart geminka-agent.service
```

Multiple copies require **different BotFather tokens** and separate `.env`, `data/`, and `downloads/` locations: do not symlink runtime directories or copy someone else's personal memory. A second local instance with the same bot ID is blocked, including manual launches. This lock does not cover another server or a container with a separate `/tmp`. AGY state is stored separately in `data/agy_sandbox/` even with `/sandbox off`; Bubblewrap is required for both modes. Authentication and quotas for a single AGY account are shared. Legacy OMP is an external server: independence requires separate gateway URLs/ports.

### 3. Running in Docker

```bash
docker compose up -d --build
docker compose logs -f geminka-agent
```

The current Docker image does not install the `agy` CLI. Inside a container, use `AGY_TRANSPORT=omp` with an OMP endpoint accessible from the container, or configure the `agy` CLI and its authentication inside the container yourself.

Legacy OMP does not provide this filesystem isolation: generation through OMP is rejected with sandbox ON. For OMP, the owner must explicitly run `/sandbox off`; isolation of the external server is configured separately.

---

## 💬 Control commands

| Command | Description |
| :--- | :--- |
| `/start`, `/help` | Columbina's greeting and help |
| `/model` | Current AGY models without duplicate reasoning levels (owner only) |
| `/reasoning` | Configure reasoning depth (`low`, `medium`, `high`; owner only) |
| `/mood` | Current emotional state and relationship level |
| `/memory` | View saved facts and long-term memory |
| `/remember <fact>` | Save a fact in SQLite FTS5/BM25 |
| `/portrait` | View the current user portrait |
| `/recall <question>` | FTS5/BM25 search of the memory archive |
| `/forget confirm` | Delete personal memory and short-term context |
| `/debug [on\|off\|status]` | Temporarily disable new memory writes |
| `/sandbox [on\|off\|status]` | Toggle the filesystem sandbox for the entire bot (owner only; ON by default) |
| `/new` (`/reset`) | Reset short-term context and the live session |
| `/conv` | Conversation management; importing a Conversation ID is available in legacy OMP |
| `/topic` (`/topics`) | Connect forum topics without a prefix (owner only) |
| `/chats` | Group menu: add by ID/@username/link, list, disable (owner only) |
| `/prefix [list\|reset]` | Comma-separated group prefixes; defaults: `коломбина`, `клумба` (owner only) |
| `/rp` | Interactive RP action reference |
| `/status` | Transport, memory, and system diagnostics |

In a group, the owner can send `/chats add`; in private, use `/chats add -1001234567890` or the add button. Addressing the bot requires a prefix at the start of the text/caption: `коломбина привет`, `клумба, привет` (“Columbina, hi”; “Klumba, hi”). A reply does not bypass the prefix. `/prefix астра, муза` replaces the list for all regular groups; `/prefix reset` restores the defaults. Topics connected through `/topic` respond without a prefix, even if the group is also enabled through `/chats`. Participants must pass `TELEGRAM_ALLOWED_USERS` (or explicitly enabled `TELEGRAM_ALLOW_ALL_USERS`); settings and buttons are owner-only. Groups use the owner's model/reasoning and separate context per user/chat/topic, without retrieving personal SQLite FTS5/BM25 memory. AGY file writes are blocked for other participants, even with `/sandbox off`. This does not prohibit file/network reads: do not enable public access for untrusted users without additional isolation. The registry is stored in the ignored `data/active_topics.json`.

To receive regular group messages, make the bot an administrator or disable Privacy Mode through BotFather (`/setprivacy`) and re-add it to the group. Otherwise Telegram may not deliver messages addressed with a text prefix.

---

## 🧪 Testing and code quality

```bash
# Run tests
uv run pytest

# Check with the Ruff linter
uv run ruff check .

# Check bash syntax
bash -n run.sh scripts/start.sh
```

Local tests do not verify `agy` authentication or Telegram, OMP, or Pinterest availability in a particular environment.

---

## 📜 License

The project is distributed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).

<div align="center">
  <i>With love, your Columbina 🌸</i>
</div>

# SQLite FTS5/BM25 memory

Persistent Telegram archive, FTS5/BM25 search, and a user portrait through MCP:
[setup, migration, and commands](docs/memory.md).
