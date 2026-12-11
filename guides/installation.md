# Installation Guide

Setting up Claude Code from scratch on macOS, including API keys, shell configuration, and MCP server integrations.

---

## Prerequisites

### Node.js

Claude Code is installed via npm and requires Node.js v16 or higher.

```bash
node --version
```

If not installed:

```bash
# Via Homebrew (recommended)
brew install node

# Or download directly from nodejs.org (LTS version)
```

---

## Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:

```bash
claude --version
```

If you get `command not found`, your npm global bin directory isn't in your PATH. Fix:

```bash
# Find where npm installs global packages
npm config get prefix

# Add to ~/.zshrc (replace with the path from above)
export PATH="$(npm config get prefix)/bin:$PATH"

# Reload
source ~/.zshrc
```

---

## Store API Keys Securely

Don't put API keys directly in your shell config. Use a separate file with restricted permissions:

```bash
touch ~/.api_keys
chmod 600 ~/.api_keys    # Only your user account can read this file
nano ~/.api_keys
```

Contents of `~/.api_keys`:

```bash
# Anthropic (required)
export ANTHROPIC_API_KEY="sk-ant-..."

# GitHub (required for GitHub MCP)
export GITHUB_TOKEN="ghp_..."

# Add others as needed (Notion, Slack, etc.)
# export NOTION_API_KEY="secret_..."
# export SLACK_BOT_TOKEN="xoxb-..."
```

Then load it in `~/.zshrc`:

```bash
if [ -f ~/.api_keys ]; then
    source ~/.api_keys
fi
```

Apply changes:

```bash
source ~/.zshrc
```

---

## Get Your Anthropic API Key

The Anthropic API is **separate** from your claude.ai subscription. It's pay-per-use and billed independently.

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account (or log in — same email as claude.ai works)
3. Add a payment method under Billing
4. Go to API Keys → Create Key
5. Copy the key (you'll only see it once) and paste it into `~/.api_keys`

**Cost note:** Typical solo developer usage on Claude Sonnet runs $10–30/month depending on session volume.

---

## MCP Servers

MCP (Model Context Protocol) lets Claude connect to external services. Each MCP server is a plugin that gives Claude new capabilities — reading GitHub repos, writing to Notion, sending Slack messages, etc.

MCP servers are configured in `~/.claude.json` (user-level, all projects) or `.claude.json` in a project root (project-specific).

### GitHub MCP (Recommended)

Lets Claude create issues, open pull requests, read repo contents, and interact with GitHub Actions.

**Get a GitHub Personal Access Token:**

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Generate new token (classic)
3. Name: "Claude Code"
4. Scopes: `repo`, `read:org`, `workflow`
5. Copy the token (starts with `ghp_`) and add it to `~/.api_keys`

**Configure:**

```bash
nano ~/.claude.json
```

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

### Filesystem MCP (Recommended)

Gives Claude enhanced access to specific directories you choose. More controlled than broad filesystem access.

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/yourname/Documents",
        "/Users/yourname/Projects"
      ]
    }
  }
}
```

Only add directories you're comfortable with Claude reading and writing to. Do not include `~/.ssh` or directories with credentials.

### Notion MCP (Optional)

```json
"notion": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-notion"],
  "env": {
    "NOTION_API_KEY": "secret_your_token_here"
  }
}
```

**Note:** Notion integrations can only access pages you explicitly share with the integration. After creating the integration at [notion.so/my-integrations](https://www.notion.so/my-integrations), share each page you want Claude to access via the page's Share menu.

### Slack MCP (Optional)

```json
"slack": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-slack"],
  "env": {
    "SLACK_BOT_TOKEN": "xoxb-your_token_here"
  }
}
```

Create the Slack app at [api.slack.com/apps](https://api.slack.com/apps). Required scopes: `chat:write`, `channels:read`, `channels:history`.

### Atlassian / Jira / Confluence MCP (Enterprise)

If your company uses Atlassian, the Rovo MCP server provides read/write access to Confluence pages and Jira issues.

```bash
# Add via CLI (handles OAuth)
claude mcp add --scope user --transport http atlassian https://mcp.atlassian.com/mcp
```

### Figma MCP (Design workflows)

```bash
# Add via CLI (handles OAuth)
claude mcp add --scope user --transport http figma https://mcp.figma.com/mcp
```

---

## Validate Your JSON

Before saving any MCP config, validate the JSON:

```bash
python3 -m json.tool ~/.claude.json
```

Common mistakes: missing comma between servers, extra comma after the last server, mismatched brackets.

---

## Verify Everything Works

```bash
# Start Claude in a project directory
cd your-project
claude

# Inside Claude, check MCP server status
/mcp
```

You should see your configured MCP servers listed as connected.

---

## Permissions

Claude will ask permission the first time it tries to run a new shell command or fetch from a new domain. Approving a command adds it to `~/.claude/settings.local.json`.

You can also pre-approve commands by editing that file directly. See the [staged rollout guide](staged-rollout.md) for what to pre-approve at each stage of development.

---

## Troubleshooting

**`command not found: claude` after install**
Your npm global bin isn't in PATH. Run `npm config get prefix`, then add `[that path]/bin` to your PATH in `~/.zshrc`.

**`Invalid API key` error**
Check that `~/.api_keys` is being sourced in `~/.zshrc`, that the key starts with `sk-ant-`, and that you've run `source ~/.zshrc` after editing.

**MCP server not connecting**
Run `/mcp` inside Claude to see the error. Usually a bad token, wrong scope, or JSON syntax error in `~/.claude.json`.

**Permission denied on npm install**
```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH="~/.npm-global/bin:$PATH"
npm install -g @anthropic-ai/claude-code
```
