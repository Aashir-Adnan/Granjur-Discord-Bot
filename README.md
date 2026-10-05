# Granjur Discord Bot

A **Discord bot that runs the day-to-day operations of a software house** (Granjur Technologies). It turns a Discord server into the team's workspace:

- **🛂 Onboarding & identity:** email-OTP verification against the company domain, a *Holding → Verified* approval queue, role hierarchy and discipline roles, client accounts, linking to the UBS-Doc site.
- **🗂️ Projects:** a twelve-channel Discord section per project, repositories per scope, project databases and versioned SQL dumps, soft delete and reactivation.
- **🎫 Tasks & tickets:** features and bugs as tasks with private ticket channels, doc pages, GitHub issues kept in sync, hierarchy and dependencies, JSON import, an archive divider and retention.
- **🎙️ Meetings:** scheduling with natural-language times, reminders, **voice recording**, **live transcription**, and an AI **meeting → tasks pipeline** (through the CSAAS backend) with an in-Discord review UI. Also *tasks from a document*.
- **⏱️ Time:** clock in/out, logged time, personal time views, daily time reports, kept in sync with the site.
- **📚 Knowledge:** browse UBS-Doc and project docs in Discord, `/explain` (answers from a project's docs), FAQs, feedback.
- **📊 Leadership:** a dashboard (tasks by module, bugs, features, meetings, FAQs), per-member evaluation from GitHub, a backlog queue.

Every command is a **multi-step UI** built from embeds, select menus, buttons, modals and autocomplete.

---

## Table of contents

- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Discord application setup](#discord-application-setup)
- [Environment variables](#environment-variables)
- [Commands](#commands)
- [Roles & permissions](#roles--permissions)
- [Server layout](#server-layout)
- [Onboarding & verification flow](#onboarding--verification-flow)
- [Meeting → tasks pipeline](#meeting--tasks-pipeline)
- [Background services](#background-services)
- [Internal HTTP routes](#internal-http-routes)
- [Database & migrations](#database--migrations)
- [Scripts](#scripts)
- [Testing](#testing)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Further documentation](#further-documentation)

---

## Architecture

```
                 ┌──────────────────────────── bot/src/index.js ────────────────────────────┐
 Discord ◄──────►│ discord.js v14 client                                                    │
 gateway         │  ├─ commands/*  (auto-loaded, permission-gated by role)                  │
                 │  ├─ handlers/interactions.js  (buttons / selects / modals / autocomplete)│
                 │  ├─ events/  memberAdd · messageCreate · voiceStateUpdate · invite cache │
                 │  ├─ services/ ~50 domain services (tasks, meetings, clock, docs, …)       │
                 │  └─ @discordjs/voice  → voiceCapture → recordings / live transcript       │
                 │                                                                          │
 UBS-Doc site ──►│ HTTP server :BOT_VERIFY_PORT (4070)                                      │
  via CSAAS      │  ├─ POST /verify                                                         │
  (secret hdr)   │  ├─ POST /internal/tasks/{status,update,create,subtask,import-check}      │
                 │  └─ GET/POST /internal/clock/{in,out,status,active}                      │
                 └───────────────┬──────────────────────────────┬───────────────────────────┘
                                 │ custom SQL layer (mysql2)    │ csaasClient (HTTP)
                                 ▼                              ▼
                           MySQL (bot DB)              CSAAS backend: transcribe → analyze → tasks
                                 │
                       GitHub REST (issues, repo contents, commits) · Nodemailer (OTP, invites)
```

---

## Tech stack

| Concern | Library |
|---------|---------|
| Runtime | Node.js ≥ 18, ES modules |
| Discord | `discord.js` 14, `@discordjs/voice`, `opusscript`, `prism-media`, `libsodium-wrappers`, `ffmpeg-static` |
| Database | MySQL via `mysql2`, with a custom abstraction layer (`bot/src/Database/`) and a Prisma-style facade (`bot/src/db/index.js`: `db.task.create(...)`, …) |
| Documents | `unpdf` (PDF), `mammoth` (DOCX) for *tasks-from-doc* |
| Crypto | `@noble/ciphers` |
| Email | `nodemailer` |
| HTTP | `node-fetch`, Node `http` |
| Tests | `node --test` |

---

## Quick start

```bash
git clone https://github.com/Aashir-Adnan/Granjur-Discord-Bot.git
cd Granjur-Discord-Bot
npm install

# 1. MySQL
mysql -u root -p -e "CREATE DATABASE granjur"

# 2. Config
cp bot/.env.example .env      # fill in the values (see below)

# 3. Schema + migrations
npm run db:init               # base schema (bot/src/Database/schema.sql)
npm run db:migrate            # numbered migrations 001…031

# 4. Slash commands
npm run deploy:commands       # set DISCORD_GUILD_ID for instant per-guild registration

# 5. Run
npm start                     # or: npm run dev  (node --watch)
```

Then run **`/init`** in the server as the owner, a CEO or a Server Manager.

---

## Discord application setup

1. <https://discord.com/developers/applications> → **New Application** → **Bot** → reset and copy the token.
2. Turn on these **privileged intents**:
   - **Server Members Intent**: needed for onboarding, `/approve`, member lists and name sync.
   - **Message Content Intent**: needed for message-based features.

   Without them the bot exits with *"Used disallowed intents"*.
3. **OAuth2 → URL Generator**: scopes `bot` and `applications.commands`. Give it **Administrator**, because project sections manage roles, overwrites and channel ordering.

---

## Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DISCORD_TOKEN` | ✅ | Bot token |
| `DISCORD_CLIENT_ID` | ✅ | Application ID |
| `DISCORD_GUILD_ID` | dev | Register commands for one guild, so they appear instantly |
| `DATABASE_URL` | ✅ | `mysql://user:pass@host:3306/granjur` |
| `DB_TYPE` | — | Database driver selector |
| `SECURITY_DB_NAME` | — | Separate DB for security logs |
| `ALLOWED_EMAIL_DOMAINS` | ✅ | Comma-separated, e.g. `granjur.com` |
| `EMAIL_USER` / `EMAIL_PASS` / `EMAIL_FROM` | ✅ | SMTP account for verification codes and invites |
| `VERIFY_BASE_URL` | — | Public URL used in verification/link messages |
| `BOT_VERIFY_PORT` | — | HTTP port for `/verify` and `/internal/*` (default **4070**) |
| `BOT_VERIFY_ALLOWED_ORIGIN` | — | CORS origin for `/verify` |
| `BOT_VERIFY_RATE_WINDOW_MS` / `BOT_VERIFY_RATE_MAX` | — | Rate limit for the HTTP server |
| `BOT_VERIFY_MAX_BODY_BYTES` | — | Request body cap |
| `BOT_TRUST_PROXY` | — | Trust `X-Forwarded-For` behind a proxy |
| `BOT_INTERNAL_SECRET` | site | Shared secret for `/internal/*`. **Unset means every internal route returns 503.** CSAAS sends it as `DISCORD_BOT_SECRET`. |
| `GITHUB_TOKEN` | — | Fallback GitHub token (issues, docs, evaluate) |
| `GITHUB_TOKENS` | — | Per-owner tokens: `owner:token,owner2:token2` (checked first) |
| `DOCS_REPO_OWNER` / `DOCS_REPO_NAME` / `DOCS_REPO_BRANCH` | — | UBS-Doc repository that is synced into MySQL |
| `DOCS_SYNC_INTERVAL_MS` | — | Docs sync period |
| `DOCS_SITE_URL` | — | UBS-Doc site URL for links |
| `UBS_DOC_PATH` | — | Local checkout of `ubs_doc/docs`, mounted read-only as a second `/docs` root |
| `MEETING_PIPELINE_ENABLED` | — | `true` to send recordings to CSAAS |
| `CSAAS_API_URL` | pipeline | CSAAS backend base URL |
| `CSAAS_ACTOR_URDD` | pipeline | CSAAS user-role id with `add_meetings`, `run_meeting_ai`, `update_meetings`, `view_meetings` |
| `CSAAS_REQUEST_TIMEOUT_MS` / `MEETING_STAGE_TIMEOUT_MS` | — | Per-request and per-stage timeouts |
| `TRANSCRIPTION_SERVICE` / `TRANSCRIPTION_API_KEY` | — | Live transcription provider |
| `TICKET_REMINDER_HOUR` | — | Hour of the daily open-ticket DM |
| `API_BASE_URL` | — | Base URL for outbound API links |
| `SEED_GUILD_ID` | scripts | Guild used by the seed scripts |
| `DEBUG` | — | Verbose logging |

> ⚠️ `.claude/rules/tests-never-touch-production.md`: the root `.env` may point at **production**. Tests must use the `db` / `getConfig` seams and never a live connection.

---

## Commands

Over 50 slash commands. Each one is a module in `bot/src/commands/` that exports `data` (a SlashCommandBuilder) and `execute`. Role requirements live in `bot/src/config/` (`command-config.json`).

### Setup & server administration

| Command | Who | What it does |
|---------|-----|--------------|
| `/init` | CEO, Server Manager | Creates the roles, onboarding channel, verification flow and global categories |
| `/setup` | Admin | Idempotently creates any missing pieces (e.g. #feedback) |
| `/migrate` | Admin | Applies server migrations: Clocked-In role, separator roles, bold category names |
| `/cleanup` | Admin | Removes leftover legacy channels/categories (protected by id) |
| `/scrap` | CEO, Server Manager | **Resets the server** to one text + one voice channel and clears its config |
| `/fix` | Admin | Grants Speak on voice channels that are missing it |
| `/reconcile` | Admin | Syncs members who joined while the bot was offline |
| `/create-channel`, `/doc-channel`, `/meeting-channel` | Leads | Creates channels (doc, meeting voice+text pair) |
| `/admin-panel` | Admin | Admin control panel |

### People & access

| Command | What it does |
|---------|--------------|
| `/verify` | Email OTP: enter a company email, get a **6-digit code**, enter it in Discord. You land in **Holding**. |
| `/backlog`, `/approve` | Leads approve Holding members and assign hierarchy and discipline roles |
| `/set-roles` | Change anyone's roles |
| `/invite` | Email server invites (batches supported) |
| `/link` | Get a code that links your Discord account to **UBS-Doc** |
| `/client-request` (`/my-requests`), `/client-tracking` | Client-facing requests and their status |

### Projects & repositories

| Command | What it does |
|---------|--------------|
| `/projects` | List, add, delete or reactivate projects, and link repos |
| `/project-setup` | Build or repair a project's **twelve-channel section** (preview + backfill) |
| `/project-members` | Inferred project membership panel |
| `/create-project-role`, `/create-project-categories` | Project roles and categories |
| `/repos` | Add or list repositories, with a scope per repo |
| `/project-db` | View or save a project's DB schema |
| `/sql-dump` | Versioned SQL dumps per project (who changed what) |

### Tasks, features & bugs

| Command | What it does |
|---------|--------------|
| `/feature` | Create a feature task (modal → repo/project → assignees) with a private channel, doc page and GitHub issue |
| `/bug` | Create a bug ticket (repo → details → tag members) |
| `/create-task` | Create a task inline, then pick repos/projects |
| `/update-task` | Pick a task and edit any field. The status change is synced to its GitHub issue. |
| `/ticket` | Change a bug's status (pending/resolved/abandoned) |
| `/close-feature`, `/resolve-bug` | Inside a ticket channel: close it with an optional `.md` write-up |
| `/fetch-my` | Your bugs, features and meetings |
| `/tasks-from-doc` | Upload PDF/DOCX/text, get AI-proposed tasks, review them like a meeting |

### Meetings

| Command | What it does |
|---------|--------------|
| `/schedule` | Natural-language time (`in 2 days at 3pm`), invitees, reminders |
| `/meetings` | Upcoming and past meetings |
| `/record` | Start or stop voice recording (optionally with a pre-meeting document) |
| `/playback` | Play back recordings |
| `/meeting-review` | Re-post the task-review UI for a meeting |

### Time tracking

| Command | What it does |
|---------|--------------|
| `/clock-in`, `/clock-out` | Track time against a task (adds a **Clocked In** role) |
| `/log-time` | Add time you already spent |
| `/my-time` | View, fix or delete your entries |
| `/time-report` | Team or per-person reports |

### Knowledge & feedback

| Command | What it does |
|---------|--------------|
| `/docs` | Browse project and framework docs (bot docs plus UBS knowledge base) |
| `/edit-docs` | Write a doc page stored in the bot DB |
| `/explain` | Ask a question and get an answer from the project's docs, with references |
| `/faq`, `/faq-answer` | Ask or search FAQs, answer them |
| `/feedback` | Post an embed to #feedback (Bug/Idea/Process/Other) |

### Leadership

| Command | What it does |
|---------|--------------|
| `/dashboard` | Overview, tasks grouped by module, bugs, features, meetings, FAQs |
| `/evaluate` | Per-member bugs, features and GitHub commits |

---

## Roles & permissions

| Kind | Roles |
|------|-------|
| System | **Holding** (verified but not yet approved), **Verified**, **Client**, **Clocked In** |
| Hierarchy | Intern, Temp, Junior Dev, Senior Dev, Associate Engineer, Quality Assurance, Project Manager, Server Manager, CEO |
| Discipline | Frontend, UI/UX, Designer, Server, Full-Stack, Database |
| Project | One role per project, which grants access to its section |

Commands are **denied by default** to users without the configured roles. The server owner and *Manage Server* always pass. A refusal names the roles that are required. **Clients** never get *Verified* and only see an allow-list of client commands and their own project's client channels.

---

## Server layout

`/init` builds the global layout (`services/globalLayout.js`):

| Category | Purpose |
|----------|---------|
| 📥 Onboarding | Welcome and `/verify` instructions (the only thing Holding members see) |
| 📢 Announcements | Team and leadership announcements |
| 💬 Casual | General chat |
| 📚 Documentation | Doc channels |
| 💡 Feedback | #feedback (Verified only) |
| 📋 Meetings | #upcoming-meetings, meeting voice/text pairs |
| *Per project* | A twelve-channel section with staff-only and client channels, ticket channels, and an **archive divider** below which finished tickets are moved and later retired (14-day retention) |
| 🗄 Archived projects | Sections of soft-deleted projects |

---

## Onboarding & verification flow

```
member joins ─► memberAdd: add Holding, upsert guildmember(status=pending), welcome in #onboarding
      │
   /verify ─► enter @granjur.com email ─► 6-digit OTP by email ─► enter code
      │          nickname ← email, stays in Holding, backlogNotify pings leads in #admin
      ▼
 /backlog or /approve ─► pick roles ─► Holding removed, Verified + roles added
```

The bot also keeps an invite-uses cache, so it can tell which invite a member used.

---

## Meeting → tasks pipeline

With `MEETING_PIPELINE_ENABLED=true`:

1. **Capture.** `/record start` (or auto-recording in meeting channels) records each speaker through `@discordjs/voice` (`voiceCapture.js`). A live transcript is posted turn by turn into the meeting channel (`transcriptFeed.js`).
2. **Pipeline stages** (`meetingPipelineWorker.js` / `meetingPipelineStages.js`): upload to CSAAS → **transcribe** → **analyze** → **propose tasks** → **report**. Each stage has a timeout and its status is persisted.
3. **Review in Discord** (`meetingReviewUI.js`): accept, edit or reject each proposed task, map it to a project and repo, and assign it to members (`meetingTaskMap.js`, `meetingRoster.js`).
4. **Commit.** The tasks are created, ticket channels opened, and GitHub issues filed idempotently by the bot.

`/tasks-from-doc` and a pre-meeting document attached to `/record start` use the same review path.

---

## Background services

| Service | Schedule | Job |
|---------|----------|-----|
| `meetingReminder` | every minute | Posts reminders in #upcoming-meetings for meetings in the next 10 minutes, tagging invitees, once per meeting |
| `ticketReminder` | daily (`TICKET_REMINDER_HOUR`) | DMs each person their open features and bugs |
| `dailyTimeReport` | daily | Time summary |
| `clockWatch` | periodic | Watches for forgotten clock-ins |
| `docsSync` | `DOCS_SYNC_INTERVAL_MS` | Syncs UBS-Doc markdown into MySQL, following its safety rules |
| `memberNameSync` | periodic | Syncs member display names to the site |
| `ticketRetire` | periodic | Retires archived tickets after 14 days |
| `backlogNotify` | on verification | Pings leads in #admin |

---

## Internal HTTP routes

Served on `BOT_VERIFY_PORT` (default 4070). The UBS-Doc site calls them **through CSAAS**, which adds the shared-secret header (`BOT_INTERNAL_SECRET`). Each request body is validated as a whole before anything is written.

| Route | Purpose |
|-------|---------|
| `POST /verify` | Verification callback |
| `POST /internal/tasks/status` | Change a task's status from the site (Discord and GitHub issue follow) |
| `POST /internal/tasks/update` | Edit a task |
| `POST /internal/tasks/create` | Create a task |
| `POST /internal/tasks/subtask` | Create a subtask |
| `POST /internal/tasks/import-check` | Validate a JSON task import (≤ 90 KB, ≤ 50 tasks) |
| `/internal/clock/in` · `/out` · `/status` · `/active` | Site clock controls |

---

## Database & migrations

- **Base schema:** `bot/src/Database/schema.sql` (`npm run db:init`).
- **Migrations:** `bot/src/Database/migrations/001…031_*.sql`, applied in order and tracked in `schema_migrations` (`npm run db:migrate`).
- **Main entities:** guild config, guild members (and `kind`, e.g. client), projects (with soft delete), project repos (with scope) and schemas, SQL dump versions, tasks (module, type, handler, scope, status, hierarchy, dependencies, `requestedBy`, `assigneeIds`), features, bug tickets, ticket docs, meetings, recordings and pipeline jobs, FAQs, clock entries, Discord-identity links, docs pages, email log.
- **Access:** through the `db` facade (`bot/src/db/index.js`), never raw connections in commands.

---

## Scripts

| npm script | Script | Purpose |
|------------|--------|---------|
| `npm start` | `bot/src/index.js` | Run the bot |
| `npm run dev` | `node --watch` | Auto-restart on changes |
| `npm run db:init` | `bot/scripts/init-db.js` | Create the base schema |
| `npm run db:migrate` | `bot/scripts/run-migrations.js` | Apply pending migrations |
| `npm run db:seed` | `bot/scripts/seed-data.js` | Seed data (`seed-projects.js` and `seed-tasks.js` also exist) |
| `npm run deploy:commands` | `bot/scripts/deploy-commands.js` | Register slash commands |
| `npm run db:query` | `bot/scripts/db-query.js` | Run an ad-hoc query |
| `npm test` | `node --test` | Unit tests |

---

## Testing

```bash
npm test
```

Tests sit next to the code (`*.test.js`) and in `bot/test/` (doc path, render, tree and sync). See **[TESTING.md](TESTING.md)** for manual test scenarios and the reasons slash commands sometimes fail to appear. **Never** point tests at the production database.

---

## Deployment

On a push to `main`, `.github/workflows/deploy.yml` SSHes into the VM (`secrets.VM_SSH_KEY`) and runs:

```bash
git checkout -- package-lock.json
git pull origin main
npm install --production
npm run db:migrate
pm2 restart granjur-bot || pm2 start bot/src/index.js --name granjur-bot
```

After adding or changing commands, run `npm run deploy:commands`.

---

## Project structure

```
Granjur-Discord-Bot/
├── bot/
│   ├── .env.example
│   ├── docs/                 # FUNCTIONALITY.md, DEMO_WORKFLOW.md, backend/, database/, frontend/
│   ├── scripts/              # init-db, run-migrations, deploy-commands, seed-*, db-query
│   ├── test/                 # doc* tests
│   └── src/
│       ├── index.js          # Client, loaders, HTTP server, background services
│       ├── commands/         # ~55 slash commands (+ colocated tests)
│       ├── handlers/interactions.js
│       ├── events/           # memberAdd, messageCreate, voiceStateUpdate, inviteUsesCache
│       ├── services/         # tasks*, meeting*, clock*, docs*, project*, ticket*, github, csaasClient, …
│       ├── utils/            # parsing, embeds, channel order, ticket archive, …
│       ├── Database/         # SQL abstraction, implementations/, schema.sql, migrations/
│       ├── db/index.js       # Prisma-style facade
│       ├── config/           # command-config.json and other config
│       ├── security/         # rateLimiter, ipUtils
│       ├── Mailer/sendEmail.js
│       └── flows/store.js    # Multi-step flow state
├── docs/superpowers/         # Design specs & implementation plans
├── .claude/                  # knowledge/, rules/, skills/, state/ (project memory)
├── .github/workflows/deploy.yml
├── CLAUDE.md
└── TESTING.md
```

---

## Further documentation

| Doc | Topic |
|-----|-------|
| [bot/docs/FUNCTIONALITY.md](bot/docs/FUNCTIONALITY.md) | Full functional spec: roles, commands, channels, events, services, data |
| [bot/docs/DEMO_WORKFLOW.md](bot/docs/DEMO_WORKFLOW.md) | End-to-end demo: join → verify → approve → tickets → close |
| [TESTING.md](TESTING.md) | Manual testing guide |
| [.claude/knowledge/](.claude/knowledge/README.md) | Deep dives: meeting recording, live transcription, scheduling, project docs, `/explain`, CSAAS integration, project sections, ticket archive, identity link, client role, site clock, task import, doc tasks, project soft delete |
| [docs/meeting-pipeline-e2e-checklist.md](docs/meeting-pipeline-e2e-checklist.md) | Meeting pipeline end-to-end checklist |
