# Substack Content Manager

A Cowork plugin for end-to-end Substack newsletter management — from ideation to publishing to growth.

## What It Does

Draft posts, plan editorial calendars, enforce brand voice, repurpose content across platforms, plan multi-part series, and audit your publication for growth opportunities.

## Setup

### 1. Install the plugin

Upload the plugin ZIP to Cowork, or place this folder in your plugins directory.

### 2. Connect Substack (recommended)

The plugin works best with the [Substack MCP Server](https://github.com/marcomoauro/substack-mcp) connected. To set it up:

1. Get your Substack credentials (session token, user ID, publication URL) from browser DevTools
2. Edit `.mcp.json` and fill in the `substack-api` environment variables
3. Restart Cowork

Without the MCP connection, the plugin still works — it generates content as local files you can paste into Substack manually.

### 3. Configure brand voice (optional)

Run `/substack:brand-check` on your first use and Claude will walk you through setting up your brand voice profile.

### 4. Connect other tools (optional)

Edit `.mcp.json` to enable integrations with your communication, analytics, project management, or design tools.

## Commands

| Command | What it does |
|---------|-------------|
| `/substack:draft-post` | Create a complete post draft with hook, sections, CTA |
| `/substack:content-calendar` | Plan your editorial calendar for weeks or months ahead |
| `/substack:repurpose` | Turn a post into Twitter threads, LinkedIn posts, carousels, etc. |
| `/substack:series-plan` | Plan a multi-part series with arc and individual outlines |
| `/substack:growth-audit` | Audit your publication and get prioritized growth recommendations |
| `/substack:brand-check` | Review any draft against your brand voice guidelines |

## Skills (auto-activated)

- **Content Creation** — Newsletter writing best practices, post structure, subject line optimization
- **Brand Voice** — Voice profile management, consistency checks, tone adaptation
- **Editorial Calendar** — Pipeline stages, calendar frameworks, publishing timing
- **Content Repurposing** — Multi-platform adaptation, cross-promotion tactics
- **Subscriber Growth** — Growth levers, conversion funnels, audit checklists

## Connectors

| Connector | Purpose | Required? |
|-----------|---------|-----------|
| `substack-api` | Create drafts, fetch posts, manage publication | Recommended |
| `~~communication` | Share published links, coordinate with collaborators | Optional |
| `~~analytics` | Track open rates, click-through data | Optional |
| `~~project-tracker` | Track editorial calendar and content pipeline | Optional |
| `~~design` | Create header images and social cards | Optional |

## Customization

- **Brand voice**: Configure your voice profile and Claude will enforce it across all content
- **Content templates**: Add your own post templates to the skills folder
- **Swap connectors**: Replace placeholder MCP servers in `.mcp.json` with your actual tools
- **Add workflows**: Create new commands for your specific publishing workflow
