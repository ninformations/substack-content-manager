# /substack:repurpose

Turn an existing Substack post into content for other platforms.

## Usage

```
/substack:repurpose
Post: [post title, URL, or "latest"]
Platforms: [twitter | linkedin | notes | carousel | video-script | podcast | all]
```

## Workflow

1. **Fetch the post** — If substack-api MCP is connected, retrieve the post content. Otherwise, ask user to paste it.

2. **Extract key elements**:
   - 3-5 core insights or takeaways
   - Quotable lines or surprising stats
   - Frameworks or models mentioned
   - The single most shareable idea

3. **Generate per platform** — For each requested platform:
   - **Twitter/X thread**: 5-8 tweets. First tweet is the hook. Last tweet links to full post.
   - **LinkedIn post**: 200-300 words. Professional framing. End with a question for engagement.
   - **Substack Note**: 2-3 sentences. Punchy insight + link to full post.
   - **Carousel**: 8-10 slide outlines (title + 1-2 lines per slide). Last slide = CTA to subscribe.
   - **Video script**: 60-90 second script. Conversational tone. One key idea.
   - **Podcast outline**: Discussion points, key quotes, suggested tangents.

4. **Publishing schedule** — Suggest a 5-7 day stagger plan for posting across platforms.

## Output

Platform-specific content pieces ready to publish, with a suggested posting schedule.
