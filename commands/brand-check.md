# /substack:brand-check

Review a draft post against your publication's brand voice and style guidelines.

## Usage

```
/substack:brand-check
Post: [paste draft, provide file, or "latest draft" if MCP connected]
```

## Workflow

1. **Load brand profile** — Check for a configured brand voice profile (local settings or brand-voice skill defaults). If none exists, offer to create one first.

2. **Full review** — Analyze the draft for:
   - **Voice consistency**: Does every section sound like this publication?
   - **Tone appropriateness**: Matches the content type (educational vs opinion vs personal)?
   - **Vocabulary**: No banned words, jargon level appropriate for audience?
   - **Opening hook**: Strong enough? Matches publication personality?
   - **CTA tone**: Natural, not jarring or overly salesy?
   - **Technical depth**: Right level for the target reader?

3. **Line-level feedback** — Flag specific sentences or paragraphs that:
   - Break voice (with suggested rewrites)
   - Feel off-brand
   - Could be strengthened

4. **Overall assessment** — Rate as:
   - ✅ On-brand and ready
   - ⚠️ Minor adjustments needed (with specific fixes)
   - 🔄 Needs significant rework (with guidance)

## Output

A structured review with line-level feedback, suggested rewrites for flagged sections, and an overall brand-alignment score.
