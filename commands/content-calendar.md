# /substack:content-calendar

Plan and manage your editorial calendar.

## Usage

```
/substack:content-calendar
Timeframe: [next 2 weeks | next month | next quarter]
Frequency: [weekly | twice weekly | bi-weekly]
Focus areas: [comma-separated topics or themes]
```

## Workflow

1. **Assess current state** — If substack-api MCP is connected, fetch recent posts to understand:
   - Current publishing cadence
   - Topics covered recently
   - Content types used
   - Any series in progress

2. **Generate calendar** — Create a week-by-week plan including:
   - Post title (working)
   - Content type (deep dive, roundup, opinion, etc.)
   - Free/paid designation
   - Target publish date and time
   - Pipeline stage (idea, outline, draft, ready)
   - Brief 1-line description

3. **Balance the mix** — Ensure variety per the editorial-calendar skill:
   - Mix of content types
   - Alternating free and paid (if applicable)
   - Seasonal or event tie-ins noted
   - Buffer/evergreen slots for low-energy weeks

4. **Save calendar** — Output as a structured markdown table or push to ~~project-tracker if connected.

## Output

A complete editorial calendar as a formatted table with dates, titles, types, and status tracking.
