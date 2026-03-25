# My Resources

A curated collection of tools, libraries, and resources I find useful across projects.

---

## Table of Contents

- [UI / Design Tools](#ui--design-tools)
- [AI Orchestration](#ai-orchestration)

---

## UI / Design Tools

Tools for building production-grade, professional-looking user interfaces.

### 21st.dev (Magic MCP)

> Generate production-grade frontend components in seconds with just a description.

- **Website:** https://21st.dev
- **GitHub:** https://github.com/21st-dev/magic-mcp
- **Type:** MCP Server / Component Generator
- **Works with:** Claude Code, Cursor, Windsurf, VSCode

**Setup with Claude Code:**

```bash
# Get API key at https://21st.dev/magic/console
npx @21st-dev/cli@latest install claude --api-key <your-api-key>
```

**Manual config** (`~/.claude/mcp_config.json`):

```json
{
  "mcpServers": {
    "@21st-dev/magic": {
      "command": "npx",
      "args": ["-y", "@21st-dev/magic@latest"],
      "env": { "API_KEY": "your-api-key" }
    }
  }
}
```

---

### shadcn/ui

> A set of beautifully designed components that you can customize, extend, and build on.

- **Website:** https://ui.shadcn.com
- **GitHub:** https://github.com/shadcn-ui/ui
- **Type:** Component Library (copy-paste model, not a dependency)
- **Works with:** Next.js, Vite, Remix, Astro, Laravel, TanStack

**Setup:**

```bash
npx shadcn init             # Initialize in your project
npx shadcn add button       # Add individual components
npx shadcn add card dialog  # Add multiple at once
```

---

### Google Stitch

> Google's AI design tool — describe a UI and get designs + code.

- **Website:** https://stitch.withgoogle.com
- **Type:** Browser-based AI Design Tool

**Workflow with Claude Code:**

1. Design your layout visually in Stitch
2. Export/copy the generated code
3. Paste into your project and refine with Claude Code

---

### Frontend Design (Claude Code Skill)

> Anthropic's built-in skill that gives Claude Code a real design brain.

- **Type:** Built-in Claude Code Skill
- **Activation:** Use `/frontend-design` in Claude Code or ask Claude to build UI

Produces higher-quality, distinctive frontend code instead of generic AI-looking output. No installation needed — already available in Claude Code.

---

### UI UX Pro Max

> An AI skill that provides design intelligence for building professional UI/UX.

- **Type:** Custom AI Prompt / Skill
- **Focus:** Design principles — spacing, typography, color theory, layout

Adds deeper design knowledge to AI coding assistants for more polished results.

---

## AI Orchestration

Tools for coordinating multiple AI agents and scaling AI-powered development.

### Ruflo

> Enterprise multi-agent orchestration framework that extends Claude Code with 60+ specialized agents.

- **Website:** https://github.com/ruvnet/ruflo
- **Type:** AI Agent Orchestration Platform
- **Requires:** Node.js 20+, Claude Code installed globally

**Key Features:**

- 60+ specialized agents (coder, tester, reviewer, architect, security, etc.)
- Self-learning routing with 89% accuracy
- 30-50% token reduction, extends Claude Code usage up to 250%
- CVE-hardened enterprise security

**Setup:**

```bash
npx ruflo@latest init --wizard
```

Or full install with MCP integration:

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/ruvnet/claude-flow@main/scripts/install.sh | bash -s -- --full
```

---

## How to Use This Repo

This is a living document. Add new tools as you discover them:

1. Pick the right category (or create a new one)
2. Add the tool with: name, description, links, type, and setup instructions
3. Keep it practical — include the commands you'll actually copy-paste
