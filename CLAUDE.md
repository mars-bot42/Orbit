# Orbit

Orbit is a Telegram bot that bridges Telegram messaging with Claude Code CLI, serving as an AI-powered personal assistant for knowledge management and coding workflows.

## Tech Stack

- **Runtime**: Bun
- **Language**: TypeScript (strict)
- **Bot Framework**: grammy (Telegram Bot API)
- **Database**: SQLite (Bun:sqlite, WAL mode)
- **AI**: Claude Code CLI (spawned as child process with stream-json protocol)
- **Deployment**: Docker + Docker Compose

## Project Structure

```
src/
├── index.ts              # Entry point, command handlers, message routing, daily cron
├── config.ts             # Environment config loader
├── db.ts                 # SQLite layer (sessions, workspaces, settings)
├── session.ts            # InteractiveSession: Telegram↔Claude communication bridge
└── stream-processor.ts   # JSON stream parser for Claude Code output
workspaces/               # Git clones and project workspaces
├── my-vault/             # Default vault workspace (OrbitOS template)
data/                     # Runtime data (orbit.db)
```

## Commands

```bash
bun install        # Install dependencies
bun run dev        # Development with watch mode
bun run start      # Production
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `BOT_TOKEN` | Yes | Telegram bot token |
| `ALLOWED_USER_ID` | Yes | Authorized Telegram user ID (single-user bot) |
| `GH_TOKEN` | No | GitHub token for repo operations |
| `DEFAULT_CWD` | No | Default working directory for vault |
| `DAILY_HOUR` | No | Hour (0-23) for daily cron, defaults to 8 |
| `DAILY_PROMPT` | No | Prompt for daily routine |

## Architecture

```
Telegram → grammy bot (index.ts)
  → Command router (DM/topic handlers)
    → InteractiveSession (session.ts)
      → Claude Code CLI subprocess (stream-json I/O)
        → Operates on workspace files
          → Auto-commit & optional GitHub sync
```

**Two session modes:**
- **Vault Mode** (default): Works with OrbitOS knowledge base. Auto-commits with `orbit:` prefix, auto-uploads new files to Telegram, optionally syncs to GitHub.
- **Coding Mode**: Full git/gh access for development tasks. Spawned in forum topic threads per workspace.

**Session lifecycle**: Sessions stored in SQLite. Idle sessions (10+ min) are reaped. Max 25 turns per session. Bot startup reaps all leftover active sessions.

**Message streaming**: Claude output is accumulated and flushed to Telegram every 1.5s, respecting 4000-char limit. Messages are edited in-place to avoid spam. Tool use triggers emoji status updates (📖 reading, ✏️ editing, 💻 running, etc.).

## Workspace System

Two types: local directories and GitHub repos (auto-cloned with GH_TOKEN). Each has an alias, path, optional repo URL, and sync flag. Users switch with `@alias` prefix or `/ws_default`.

## Daily Cron

Runs at `DAILY_HOUR`, posts to the Daily forum topic, triggers `/start-my-day` skill which reads yesterday's note, finds active projects, fetches AI content, and generates a structured daily plan.

## OrbitOS (Vault Mode Knowledge Base)

OrbitOS is an Obsidian-based personal productivity framework used as the vault workspace. It's the "brain" of the agent — a structured knowledge base that Claude reads and writes to manage the user's information.

**Folder structure:**
- `00_收件箱/` (Inbox) — Quick captures for later processing
- `10_日记/` (Daily) — Daily logs in YYYY-MM-DD.md format, AI-generated
- `20_项目/` (Projects) — Active projects using C.A.P. layout (Context, Actions, Progress)
- `30_研究/` (Research) — Deep research notes with AI organization
- `40_知识库/` (Wiki) — Atomic, reusable concept definitions
- `50_资源/` (Resources) — Curated external content (newsletters, product launches)
- `90_计划/` (Plans) — Execution plans, archived after completion
- `99_系统/` (System) — Templates, prompts, archives

**Skills** (`.agents/skills/`): Reusable AI workflows — `/start-my-day`, `/kickoff`, `/research`, `/ask`, `/parse-knowledge`, `/archive`, `/ai-newsletters`, `/ai-products`, etc.

**Knowledge graph**: Uses `[[wikilink]]` syntax for connections between notes. Claude auto-generates links during work.

## Key Design Decisions

- **Single user**: All requests validated against `ALLOWED_USER_ID`
- **Claude spawned with `--dangerously-skip-permissions`**: User is trusted
- **No test suite**: Validation via live Telegram interaction
- **Forum topics**: Used for organizing different workspaces/tasks in a Telegram supergroup (Daily, Inbox, per-project coding topics)
