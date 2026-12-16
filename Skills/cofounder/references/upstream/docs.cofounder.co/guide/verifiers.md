# Verifiers

Source: https://docs.cofounder.co/guide/verifiers
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Create or improve paid ad creative, campaign images, supplied videos, copy, website designs and market strategy from context and optional content.

Choose a verifier and provide the goals and references it should work from.
The working agent creates or improves the deliverables and returns the finished
output after rubric checks pass. Content uses independent automated checks alongside agent inspection; the other
verifiers use agent evaluation. Website runs also include an
implementation handoff for the agent with access to the customer repository and
services.

| Verifier | Output |
| --- | --- |
| `content` | Static ads, campaign images, reviewed videos and accompanying copy saved to the company Library with preview and download links |
| `copy` | Finished text, including image-ad copy |
| `website` | Library ZIP containing improved frames, implementation files and an implementation handoff selected from your brief |
| `market` | Market strategy covering the ICP, audience and approach to building the business |

Website runs use public URLs or screenshots. They do not require source code,
a repository or a custom domain, and the output is a design handoff rather than
a working customer application. Content runs create assets; they do not publish posts or launch campaigns.

Use `copy` for image-ad wording. Supply the image to review its headline,
on-image wording and accompanying copy together; the result is finished text.
Use `content` for static ads, campaign images and reviewing supplied
creative before showing it to the
founder, uploading ad assets, or posting. For Meta, Instagram, and TikTok
carousels, use `social_posts_produce` on the full Cofounder MCP (`/mcp`).

Content runs default to one finished piece. Open briefs compare a few text
concepts before producing only the selected direction. For organic posts,
the worker can research a hook or format when the brief leaves it open. For
paid ads, include any Ad Library examples in the brief. The worker can
proceed without them.

Supply existing images or videos in `content` for review or edits.
Content runs cannot generate footage. Include any
existing generation brief or context. The agent inspects them first, preserves
useful work and can return an already suitable piece unchanged.
