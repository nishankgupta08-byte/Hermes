# Antigravity CLI docs, condensed

Source pages reviewed:
- `/docs/cli-getting-started`
- `/docs/cli-using`
- `/docs/cli-features`

## Install
- macOS/Linux: `curl -fsSL https://antigravity.google/cli/install.sh | bash`
- Windows PowerShell: `irm https://antigravity.google/cli/install.ps1 | iex`
- Windows CMD: `curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd`

## Authentication
- Tries secure keyring first.
- If no saved session exists, falls back to browser-based Google sign-in.
- Local machine: opens the default browser.
- SSH/remote: prints a secure authorization URL, then expects the auth code to be pasted back.
- `/logout` removes saved credentials.

## Config and files
- Settings: `~/.gemini/antigravity-cli/settings.json`
- Keybindings: `~/.gemini/antigravity-cli/keybindings.json`
- Plugins: `~/.gemini/antigravity-cli/plugins/<plugin_name>/`

## Useful slash commands
- `/config`, `/settings`
- `/permissions`
- `/resume` / `/switch`
- `/rewind` / `/undo`
- `/rename <name>`
- `/model`
- `/keybindings`
- `/statusline`
- `/tasks`
- `/skills`
- `/mcp`
- `/open <path>`
- `/usage`
- `/logout`
- `/agents`

## Prompt helpers
- `@` path autocomplete
- `esc esc` clears prompt when not streaming
- `!` runs a terminal command
- `?` opens help / slash command list

## Permissions and sandbox
- Permission modes: `request-review`, `always-proceed`, `strict`, `proceed-in-sandbox`
- Launch overrides: `--sandbox`, `--dangerously-skip-permissions`
- Sandbox setting: `enableTerminalSandbox` in `settings.json` (default `false`)

## Plugins
- Plugins can bundle skills, agents, rules, MCP servers, and hooks.
- They are staged locally and auto-discovered once installed.

### Packaging Hermes Skills as an Antigravity Plugin

Antigravity's `plugin import` only pulls from Gemini/Claude extensions — it cannot directly import Hermes skills. To make Hermes skills available in Antigravity, build a custom plugin:

1. **Create plugin directory structure**
   ```bash
   mkdir -p ~/.gemini/antigravity-cli/plugins/<plugin-name>/skills
   ```

2. **Write plugin.json manifest**
   ```json
   {
     "name": "<plugin-name>",
     "version": "1.0.0",
     "description": "Hermes skills for Antigravity",
     "author": "Hermes Agent",
     "license": "MIT",
     "skills": "skills/",
     "agents": "agents/",
     "rules": "rules/",
     "mcp": "mcp/",
     "hooks": "hooks/"
   }
   ```

3. **Copy Hermes skills recursively** (any directory containing SKILL.md)
   ```python
   # From Hermes skills dir (~/.hermes/skills) to plugin skills dir
   for root, dirs, files in os.walk(hermes_skills_dir):
       if "SKILL.md" in files:
           shutil.copytree(root, plugin_skills_dir / Path(root).name)
   ```
   This captures nested category directories (e.g., `autonomous-ai-agents/`, `prowl/`, `linkedin-skills/`).

4. **Install the plugin**
   ```bash
   agy plugin install ~/.gemini/antigravity-cli/plugins/<plugin-name>
   ```
   Installs to `~/.gemini/config/plugins/<plugin-name>/` and enables automatically.

5. **Verify**
   ```bash
   agy plugin list
   # Shows: <plugin-name> (enabled, 1.0.0) — Components: N skills
   ```

**Pitfalls**
- `agy plugin import` does NOT see Hermes skills — only Gemini/Claude extensions.
- Copy recursively by SKILL.md presence, not by top-level directory — Hermes organizes skills in category subdirectories.
- Plugin installs to `~/.gemini/config/plugins/` (not the staging dir).
- Large plugins (250+ skills) may cause `agy -p` to timeout on skill enumeration.

## Subagents
- `/agents` opens the panel for active/completed subagents.
- Subagents can run in parallel and request approvals.

## Keybindings
- `~/.gemini/antigravity-cli/keybindings.json`
- Malformed JSON falls back to defaults for broken actions.
- Docs list default bindings for clear, submit, cancel, exit, suspend, editor, approval yes/no, navigation, clipboard, undo/redo, and newline insertion.
