# Substack Content Manager — Claude Cowork Plugin

## Project Overview

This is a Claude Cowork plugin for managing Substack newsletters end-to-end. It provides slash commands and auto-activated skills for content creation, editorial planning, brand voice enforcement, content repurposing, and subscriber growth.

## Plugin Structure

```
.claude-plugin/plugin.json  → Plugin manifest (name, version, description)
.mcp.json                   → MCP server connectors (Substack API + optional tools)
commands/                   → Slash commands users invoke explicitly
skills/                     → Domain knowledge Claude draws on automatically
```

## How It Works

- **Skills** are automatically loaded when Claude detects relevant context (e.g., user asks about writing a newsletter → content-creation.md activates)
- **Commands** are triggered explicitly via `/substack:<command-name>` (e.g., `/substack:draft-post`)
- **Connectors** in `.mcp.json` wire Claude to external tools via MCP servers. The primary connector is `substack-api` using [marcomoauro/substack-mcp](https://github.com/marcomoauro/substack-mcp). Placeholder connectors (`~~communication`, `~~analytics`, `~~project-tracker`, `~~design`) should be replaced with actual MCP server URLs.

## Commands Reference

| Command | File | Purpose |
|---------|------|---------|
| `/substack:draft-post` | `commands/draft-post.md` | Create a complete newsletter draft |
| `/substack:content-calendar` | `commands/content-calendar.md` | Plan editorial calendar |
| `/substack:repurpose` | `commands/repurpose.md` | Turn a post into multi-platform content |
| `/substack:series-plan` | `commands/series-plan.md` | Plan multi-part series with arc |
| `/substack:growth-audit` | `commands/growth-audit.md` | Audit publication for growth opportunities |
| `/substack:brand-check` | `commands/brand-check.md` | Review draft against brand voice |

## Skills Reference

| Skill | File | Auto-triggers when |
|-------|------|--------------------|
| Content Creation | `skills/content-creation.md` | Writing or drafting newsletter content |
| Brand Voice | `skills/brand-voice.md` | Reviewing tone, style, or voice consistency |
| Editorial Calendar | `skills/editorial-calendar.md` | Planning content schedule or pipeline |
| Content Repurposing | `skills/content-repurposing.md` | Adapting content for other platforms |
| Subscriber Growth | `skills/subscriber-growth.md` | Discussing growth, subscribers, or promotion |

## Development Guidelines

### Editing Skills
- Skills are markdown files — no code, no build steps
- Keep skills concise: Claude is smart, only add what it doesn't already know
- Use tables and structured formats for quick reference
- Avoid duplicating information across skills

### Adding New Commands
- Create a new `.md` file in `commands/`
- Follow the pattern: `# /substack:<command-name>` → Usage → Workflow → Output
- Commands should reference skills by name when they need domain knowledge
- Always include a fallback for when MCP connectors are not available

### Adding New Skills
- Create a new `.md` file in `skills/`
- Focus on Substack-specific knowledge that Claude wouldn't have by default
- Keep each skill focused on one domain area

### MCP Connectors
- `substack-api` is the primary connector — requires session token, user ID, and publication URL
- Placeholder connectors use `~~category` naming convention (following Anthropic's pattern)
- To add a real connector, replace the placeholder with actual MCP server config in `.mcp.json`

## Substack MCP Setup

The plugin uses [substack-mcp](https://github.com/marcomoauro/substack-mcp) which requires:

1. `SUBSTACK_PUBLICATION_URL` — Your newsletter domain (e.g., `https://yournewsletter.substack.com`)
2. `SUBSTACK_SESSION_TOKEN` — Found in browser DevTools → Network → Cookie → `substack.sid` or `connect.sid`
3. `SUBSTACK_USER_ID` — Found in DevTools → Network → `publication_user` response → `user.id`

These go in `.mcp.json` under `substack-api.env`. Never commit filled-in credentials.

## Dependencies

- No code dependencies — everything is markdown and JSON
- Optional: Node.js (for `npx` to run the Substack MCP server)
- Optional: Docker (alternative way to run the Substack MCP server)
