---
name: riftland-social-post
description: "One social media post for a business on Instagram, TikTok or Facebook: the image in the right format (4:5 feed by default, 1:1, 9:16), a suggested caption and hashtags, with the brand's look read from its site or profile. Use when: \"una imagen para el Instagram de mi negocio\", \"un post para Facebook\", \"una publicación con texto y hashtags\", \"una historia para mañana\", \"make an Instagram post for my shop\". NOT for: a carousel or a matching series (use social-carousel); a paid ad with headline and call to action (use static-ads-campaign); a product video (use ecommerce-product-video); a YouTube thumbnail (use youtube-thumbnail)."
version: 1.0.0
---

# A social media post for a business

One post that looks like the business and is ready to publish: the image in the right format, a caption and hashtags. The user approves the text before anything is generated.

## Ask (only if unknown)
What the post announces or shows, and the network if it changes the format. Infer the rest: a bakery that opens early on Sundays needs no more questions.

## Formats
| Where | Format |
|---|---|
| Instagram or Facebook feed (default) | 4:5 |
| A square post, LinkedIn | 1:1 |
| Stories, reels cover, TikTok | 9:16 |
| Several images in one post | skill `social-carousel` |

## Brand
- Reuse first: `brands_list`, then `brand_get` for palette, type and tone.
- No brand kit and a website: `brand_create` with its `url` (about a minute, free).
- Only a social profile: ask for two or three words for the style and the main colors, or a photo of the place or product.

## Text on the image
- Short: at most six words («Domingos desde las 8»). Write it exactly as it must read, with accents, and show it to the user before generating.
- Prices, dates and hours only from the user.
- No text at all is often better for the feed: the caption carries the message.

## Make it
1. `plan` with the user's words plus the format, the brand's look and the exact text in quotes. Every image model renders 4:5 natively: a request that names the feed, a post or Instagram plans 4:5 on its own, and `format` 4:5 (or 1:1, 9:16) fixes it when the user chose. Show the plan in one line with its price.
2. `create` with the `max_credits` the user agreed to, then `jobs_wait` if it is still running.
3. The same post in 9:16 for stories: `edit_image` with `action` expand and `aspect_ratio` 9:16, or ask `plan` for a new one in 9:16 with the first as a reference.

## Caption and hashtags
- You write them. A first line that hooks, one to three short lines, a call to action («Te esperamos», «Reservá por mensaje»). Same voice as the business; rioplatense «vos» if they write that way.
- Three to eight hashtags: the business or brand, the category, the place (#PanaderíaPalermo), one or two broad ones. No banned or spammy tags.
- Offer one alternative caption, never more than two.

## Deliver
The image link, the caption and the hashtags ready to copy, one line with credits and balance, and the next step: the 9:16 version, a variant, or scheduling it themselves.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- With their website or profile open: `page_context` (an `instagram_profile` or a landing), then `extract_brand` for logo, palette, fonts and tone, and `collect_images` for photos of the place or product. Pass the brand to `brand_create` if they want it saved.
- `pick_element` to let them point at the photo to build on; `import_to_riftland` to turn it into an id.
- Show the caption and the text on the image with `ask_user` for approval before generating; the price goes through `request_approval`.
- Deliver with `show_results`, the caption beside it.

## Go deeper
Free to read, no credits. Open only what this request needs: call `guide` with `topic` set to the ref, or, when the skill is installed from the repository, open the file named after it.
- `technique:image-prompting`: Prompting an image. File: `riftland-prompting/references/technique-image-prompting.md`
- `technique:text-on-image`: Text on an image. File: `riftland-prompting/references/technique-text-on-image.md`

## Riftland essentials (every job)
- Reply in the user's language. Tool errors and job stages come in Spanish: translate them when needed.
- Questions: ask only what you can't infer, at most 4, as labeled options, and skip what the conversation already answers. Default the rest and say your defaults in one line.
- Riftland results: reuse them by id (`ast_…`, or the job id `job_…` / `job_…#2`) in any file field, and look at them with `media_view` (image, video frames, audio waveform). Never download a result to look at it or to upload it again.
- User files: pass public https file URLs as they are. Attached in Claude: `media_upload` (`filename`), then run its `curl` on `/mnt/user-data/uploads/<name>` in your sandbox. With a shell, the same on the local file. No sandbox, no network or a failed PUT: `media_upload_widget` (the user drops the files in the chat and you get the ids in their next message); in clients without MCP Apps, the `browser_upload_url` of `media_upload`.
- Words: for an image or a video you write the prompt and pick the model from the shortlist (`models_explore` `list`), then call `generate_image` / `generate_video` (skill `create`): the prompt reaches the model as you wrote it. In the studios Riftland runs no LLM over MCP either: scripts, ad copy and brand texts come from you, in the tool's fields (`script`, `copy`, `concepts`, `manual`). The user pays only for the media.
- Spending, images and videos (`create`, `generate_image`, `generate_video`): always send a `max_credits` the user agreed to in this conversation; a price above it spends nothing. No `quote` needed.
- Spending, studios and every other paid tool: `quote` with the same tool and arguments before running it, and tell the user the credits. Get a yes above 100 credits unless they already approved that spend. Not enough credits: don't run it; share the buy link and offer a cheaper option.
- Waiting: `jobs_wait` with every job id (`timeout_seconds` up to 55). Call it again while any job is queued or running, with a short progress note every few calls. If you can't keep waiting, share the `appUrl` and resume later with `jobs_get`.
- `awaiting_approval`: show the `preview`, say what to check and how many credits a reject gives back (`refundOnReject`); `job_action` `approve` or `reject` only on the user's word.
- Deliver: the result links (`url`; `downloadUrl` to keep the file; `appUrl` to edit or remix) and one summary line: what was made, the credits charged and the `balance`. No ids, JSON or assembled prompts unless the user asks (keep the ids to reuse results).
- A failed job is refunded automatically: say so. Retry at most once, and only when the error says it is transient; otherwise show the error's own fix.
- Tools: A tool a skill names that is not in your tool list still works when you call it by name. To have every tool listed, call `tools_profile` with `profile` `full` when the user asks for a studio tool directly.
- Other skills are named by id: load them with `skill_get` (`skill_id`), or use them directly if installed as `riftland-<id>`.
