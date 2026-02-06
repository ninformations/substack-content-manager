# /substack:draft-post

Create a publication-ready Substack post draft.

## Usage

```
/substack:draft-post
Topic: [your topic or working title]
Type: [deep dive | opinion | guide | roundup | interview | case study]
Audience: [who is this for]
Paywall: [free | paid | mixed]
```

## Workflow

1. **Confirm inputs** — If topic is vague, ask one clarifying question before proceeding.

2. **Generate outline** — Create a structured outline with:
   - Working title (optimized for email subject — 40-60 chars)
   - Subtitle (the explanatory hook beneath the title)
   - Section breakdown with estimated word counts
   - Suggested images or embeds

3. **Write the draft** — Following the content-creation skill:
   - Open with a compelling hook (2-3 lines)
   - Bridge to core content
   - Write each section with subheadings
   - Include a clear CTA at the end
   - If `mixed` paywall: suggest optimal paywall placement

4. **Brand voice check** — If brand voice profile exists, review the draft against it.

5. **Create draft on Substack** — If substack-api MCP is connected:
   - Push the draft to Substack using `create_draft` tool
   - Confirm draft URL with the user
   - If not connected: output the post as a formatted markdown file ready to paste

6. **Suggest repurposing** — Offer to create social media versions using the repurposing skill.

## Output

A complete post draft with title, subtitle, body content, suggested images, and CTA. If MCP connected, the draft is created directly in Substack.
