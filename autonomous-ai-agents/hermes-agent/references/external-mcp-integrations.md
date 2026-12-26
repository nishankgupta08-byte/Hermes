# External MCP Integrations

Some MCP servers and toolsets provide their own installers that register the MCP server in Hermes config AND install a companion skill. These bypass the standard `hermes mcp add` flow because they also deliver workflow instructions (skills) that teach the agent how to use the tools effectively.

## REA — Reverse Engineer Anything

**Repo:** https://github.com/morluto/rea  
**Website:** https://rea.tools/  
**NPM:** `rea-agents`

REA is a comprehensive reverse-engineering toolkit that connects your agent to tools for inspecting native binaries, JavaScript/Electron apps, .NET assemblies, websites, Android apps, firmware, and recorded runtime/network activity.

### Install

```bash
# One-shot setup for Hermes (recommended)
npx rea-agents setup --client hermes --yes

# Dry-run to preview the plan
npx rea-agents setup --client hermes --dry-run
```

**What the installer does:**
1. Registers the REA MCP server in Hermes configuration (stdio transport)
2. Installs the `reverse-engineer-anything` skill to the Hermes skills directory

### Post-Install

Restart Hermes Agent (or run `hermes chat`) to load the new skill and MCP connection.

### Capabilities (263 tools)

- **Native binaries**: decompilation via Ghidra, IDA Pro, Hopper, Kuna
- **JavaScript/Electron**: module graph, Electron IPC boundaries, ASAR extraction
- **.NET assemblies**: decompilation via jadx-headless-mcp
- **Websites**: DOM inspection, network tracing
- **Android**: APK analysis
- **Firmware**: binary analysis
- **Runtime/network**: recorded activity replay

### Native Analysis Providers

For native binary decompilation, configure one provider:

| Provider | Setup | Notes |
|----------|-------|-------|
| **Ghidra** | Set `GHIDRA_INSTALL_DIR` to extracted Ghidra 12.x (>=12.2) release | Free, open-source |
| **IDA Pro** | Set `REA_IDA_MCP_CONFIG` to upstream IDA MCP registration JSON | Commercial |
| **jadx** | Download jadx-headless-mcp 0.7.1 JAR, set `REA_JADX_MCP_JAR` to its path | For .NET/Android |
| **Kuna** | Set `REA_KUNA_COMMAND` to kuna executable (verified 1.1000) | Commercial |

### Usage

Ask your agent:

```
Understand how search works in the Notes app, show me the evidence, and build a
similar feature for my project.
```

Replace "Notes" with your target app and the feature you want to understand.

### CLI Alternative

```bash
# Analyze extracted JavaScript/Electron app
npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json

# Install global `rea` command
npm install --global rea-agents
rea --help
```

### Update

```bash
# Global npm/Bun install
rea update

# npx users
npx rea-agents@latest setup --client hermes --yes
```

---

## Other External MCP Integrations

*Add new integrations here as they are discovered.*

### Pattern for Future Integrations

When a tool provides an installer like REA:

1. **Run the installer with `--dry-run` first** to see what it will modify
2. **Verify it targets the correct Hermes profile** (checks the active config location)
3. **Restart Hermes** after installation to load MCP tools and skills
4. **Check `hermes mcp list`** to confirm the server is connected
5. **Check `hermes skills list | grep <name>`** to confirm the skill is installed

### Common Issues

**Config backup**: The REA installer creates a backup of the configuration file. If the installer fails or you need to rollback, restore from that backup.

**Duplicate skill names**: Some integrations may install skills with names that conflict with existing skills. The REA skill is named `reverse-engineer-anything` which is unique. If a conflict occurs, the installer will warn — use `hermes skills inspect <identifier>` to compare before overwriting.

**Node.js version**: REA requires Node.js 18+. Ensure `node --version` shows 18.x or higher before running the installer. If using nvm, run `nvm use 18` first.
