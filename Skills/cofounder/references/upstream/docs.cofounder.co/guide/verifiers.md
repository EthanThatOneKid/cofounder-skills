# Verifiers

Source: https://docs.cofounder.co/guide/verifiers
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Create or improve paid ad creative, campaign images and videos, copy, website designs and market strategy from context and optional content.

Choose a verifier and provide the goals and references it should work from.
The working agent creates or improves the deliverables and returns the finished
output after rubric checks pass. Content uses independent automated checks alongside agent inspection; the other
verifiers use agent evaluation. Website runs also include an
implementation handoff for the agent with access to the customer repository and
services.

| Verifier | Output |
| --- | --- |
| `content` | Finished paid ad creative, campaign images and videos, and accompanying copy saved to the company Library with preview and download links |
| `copy` | Finished text, including image-ad copy |
| `website` | Library ZIP containing improved frames, implementation files and an implementation handoff selected from your brief |
| `market` | Market strategy covering the ICP, audience and approach to building the business |

Website runs use public URLs or screenshots. They do not require source code,
a repository or a custom domain, and the output is a design handoff rather than
a working customer application. Content runs create assets; they do not publish posts or launch campaigns.

Use `copy` for image-ad wording. Supply the image to review its headline,
on-image wording and accompanying copy together; the result is finished text.
Use `content` for paid ad creative, finished campaign images and videos, and
reviewing raw `media_generate` images or videos before showing them to the
founder, uploading ad assets, or posting. For Meta, Instagram, and TikTok
carousels, use the dedicated social carousel workflow (`social_carousels_*`,
or `slideshows_generate` when managed carousels are unavailable on the plan) on
the full Cofounder MCP (`/mcp`) instead of `content`; `/mcp/founder` exposes
only verifier operations.

Content runs default to one finished piece. Open briefs compare a few text
concepts before producing only the selected direction. Static ad images and
videos use creative research, reference inspection and media production. Supply
existing images or videos in `content` to review or improve them. Include any
existing generation brief or context. The agent inspects them first, preserves
useful work and can return an already suitable piece unchanged.
