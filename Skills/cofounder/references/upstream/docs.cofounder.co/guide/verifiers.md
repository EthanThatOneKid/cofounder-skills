# Verifiers

Source: https://docs.cofounder.co/guide/verifiers
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Create or improve copy, website designs and market strategy from a brief and optional draft.

Choose a verifier and provide the goals and references it should work from.
The working agent creates or improves the deliverables and returns the finished
output after checking it against the rubric. Website runs also include an
implementation handoff for the agent with access to the customer repository and
services.

| Verifier | Output |
| --- | --- |
| `copy` | Finished text, including image-ad copy |
| `website` | Library ZIP containing improved frames, implementation files and an implementation handoff selected from your brief |
| `market` | Market strategy covering the ICP, audience and approach to building the business |

Website runs use public URLs or screenshots. They do not require source code,
a repository or a custom domain. The result is a design handoff for the
person or agent who will implement the site.

Use `copy` for image-ad wording. Supply the image to review its headline,
on-image wording and accompanying copy together. The result is finished text.

For [social videos and carousels](/guide/slideshows), use the Social skill.
For paid creative, use the Ads skill. Both are available through the full
Cofounder MCP (`/mcp`).
