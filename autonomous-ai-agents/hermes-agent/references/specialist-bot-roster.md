# Specialist Bot Roster — From Delegate_Task Subagents to Persistent Bots

This reference documents the pattern for converting a set of domain-specialist
`delegate_task` subagents into persistent Hermes Bot profiles that appear in
the desktop app's **Bots** tab, can message each other, run routines, and
participate in group chats.

## When to Use This Pattern

- You have a fixed set of domain specialists (created via `delegate_task` or
  conceived as roles) that you want to make permanently available.
- You want each specialist to have its own isolated config, memory, skills,
  and persistent chat history.
- You want specialists to discover and message each other via `@mention`
  in the desktop app.
- You want to schedule per-specialist routines (cron jobs) that land in
their own chat.

## The 12-Domain Specialist Set (Example)

| Domain | Profile Name | Description Template |
|---|---|---|
| 3D Graphics & WebGL | `3d-graphics` | "3D Graphics & WebGL Specialist — Three.js, WebGL, shaders, immersive 3D web experiences (37 skills)" |
| Game Development | `game-dev` | "Game Development Specialist — Web-based games with Three.js, game systems, enemies, combat, assets, deployment (25 skills)" |
| Design & UI Systems | `design-ui` | "Design & UI Systems Specialist — Cinematic web design, design systems, scroll-driven storytelling, animations, typography (98 skills)" |
| Creative & Generative | `creative-gen` | "Creative & Generative Specialist — AI-powered creative tools, generative art, video, illustrations, diagrams, creative coding (24 skills)" |
| AI Agents & Automation | `ai-agents` | "AI Agents & Automation Specialist — Configuring, orchestrating, extending AI agents, CLI tools, automation workflows (12 skills)" |
| Research & Analysis | `research` | "Research & Analysis Specialist — Competitive analysis, web research, academic papers, financial research, multi-agent debate (10 skills)" |
| Productivity & Documents | `productivity` | "Productivity & Documents Specialist — Document processing, meeting notes, email, office automation, PDF, personal workflows (16 skills)" |
| Social Media & Content | `social-media` | "Social Media & Content Specialist — LinkedIn, X/Twitter, YouTube, Instagram, WhatsApp content, analytics, strategy (48 skills)" |
| Security | `security` | "Security Specialist — Password management, PII sanitization, web application penetration testing (3 skills)" |
| Finance | `finance` | "Finance Specialist — Financial modeling, stock research, investment analysis (3 skills)" |
| Software Development | `software-dev` | "Software Development Specialist — Code review, GitHub workflows, testing, debugging, CI/CD, documentation (26 skills)" |
| Specialized Applications | `specialized-apps` | "Specialized Applications Specialist — Customer support agents, digital twins, UX testing, physics simulations, enterprise AI, SQL querying (14 skills)" |

**Total: 316 skills across 12 domains.**

## Creation Procedure

```bash
# One-liner per specialist (run from any shell)
hermes profile create <profile-name> --description "<Role Title> — <one-line scope> (<N> skills)"

# Example:
hermes profile create 3d-graphics --description "3D Graphics & WebGL Specialist — Three.js, WebGL, shaders, immersive 3D web experiences (37 skills)"
```

**What this does:**
- Creates `~/.hermes/profiles/<name>/` with config.yaml, .env, SOUL.md, skills/
- Copies API keys from the active profile (bot tokens/allowlists excluded)
- Shares OAuth logins with the default profile (use `--isolated-auth` to copy)
- Registers a wrapper script at `~/.local/bin/<name>` for direct CLI access
- Makes the profile visible in the running gateway and desktop app Bots tab

## Post-Creation Customization

| Task | Command / Location |
|---|---|
| Edit personality / system prompt | `~/.hermes/profiles/<name>/SOUL.md` |
| Pin a different model | `hermes -p <name> model` or desktop: right-click bot → Edit → Model |
| Set up routines (cron) | `hermes -p <name> cron add ...` or desktop: right-click bot → Routines |
| Generate avatar / pick pet | Desktop app: right-click bot → Edit → Avatar |
| Isolate auth (copy OAuth tokens) | `hermes profile create --isolated-auth --clone-from <name> <new-name>` |
| Add/remove skills | `hermes -p <name> skill install <skill>` / `hermes -p <name> skill remove <skill>` |
| Point at a custom/local endpoint | `hermes -p <name> config set model.provider <provider>` then `model.base_url <url>`, `model.default auto`, `model.api_mode chat_completions`, `model.key_env <ENV_VAR>` (one pair per call — see pitfall below) |

## Adding a Bot to an Existing Fleet

When a roster already exists (e.g. an orchestrator plus N specialists) and you add
one more specialist, the profile creation is the same, but the orchestrator must
also learn about it or it will never delegate there:

1. `hermes profile create <name> --description "<Role> — <scope>"`
2. Set the model/endpoint (see table above)
3. Write `~/.hermes/profiles/<name>/SOUL.md` with the role, domain, skills, and a
   `delegation_pattern` describing when the orchestrator should send work
4. **Register it in the orchestrator**: patch `~/.hermes/profiles/orchestrator/SOUL.md`
   — add a row to its fleet table (profile, title, domain, when-to-delegate) AND a
   line to its routing-heuristics list (e.g. `- **Reverse engineering** → @<name>`)
   so the orchestrator both knows the bot exists and knows when to route to it
5. Verify with `hermes profile list`

## Bot-to-Bot Messaging

Once created, each bot's canonical **Bot Chat** (opened by clicking the bot in the
Bots tab) includes the messaging protocol in its system prompt. Bots can:

- **DM another bot**: `@target-bot your message` — delivers to target's Bot Chat
- **Group chat**: Create a group (Bots tab → New Group), add multiple bots
- **Routines**: Scheduled cron jobs named `[bot:<name>] <routine>` run in the bot's chat
- **@mention routing**: The roster (names + roles from title/description) is injected
  into every Bot Chat's system prompt so bots know who does what

## Pitfalls & Rules

- **Profile names must be lowercase alphanumeric** — `hermes profile create` enforces this
- **`hermes config set` accepts ONE key-value pair per call** — passing several
  (`config set a b c d`) fails with `unrecognized arguments`, and a bash loop that
  chains them on one line fails the same way. Either call it once per key, or loop
  the keys in `execute_code` with `subprocess.run([...])` and check `returncode` per
  pair — that reports which key failed instead of a bare CLI parse error.
- **Locally-authored hub skills are NOT auto-synced into a new profile** —
  `hermes profile create` bundles the shipped skill set only; a custom skill that
  lives in `~/.hermes/skills/<name>/` must be linked into the new profile manually:
  `ln -sf ~/.hermes/skills/<name> ~/.hermes/profiles/<profile>/skills/<name>`
  (verify the `SKILL.md` is reachable before trusting the bot has it).
- **Editing a profile's `SOUL.md` requires a read before the write** — `write_file`
  refuses to overwrite an existing `SOUL.md` it has not seen fully this turn;
  `read_file` the current contents first, then merge the change or rewrite.
- **Descriptions become the bot's "Title" in the roster** — keep them under ~120 chars
- **OAuth logins are shared by default** — if a bot needs its own Codex/Anthropic login,
  run `hermes -p <name> auth add <provider>` inside that bot's profile
- **Bot tokens/allowlists are NOT copied** — messaging platform connections must be
  set up per bot if needed (`--clone-channels` copies but risks token collision)
- **The default profile cannot be deleted** — specialist bots are additional profiles
- **Gateway must be running** for bots to appear in the desktop app (`hermes gateway restart`)
- **Wrapper scripts** (`~/.local/bin/<name>`) run `hermes -p <name> chat` — use for quick CLI access

## Verification

```bash
# List all profiles (◆ marks active)
hermes profile list

# Check a specific bot's chat
hermes -p 3d-graphics chat

# Verify gateway serves all profiles
hermes gateway status
```

## Related References

- `references/background-systems.md` — delegation, cron, kanban, curator
- `references/projects-and-folders.md` — project-linked profiles and worktrees
- `references/configuration.md` — config.yaml sections, toolsets, model pins
- Bot Mode docs: https://hermes-agent.nousresearch.com/docs/user-guide/bot-mode
- Profiles docs: https://hermes-agent.nousresearch.com/docs/user-guide/profiles
