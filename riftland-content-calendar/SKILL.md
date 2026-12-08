---
name: riftland-content-calendar
description: "A content plan for two to four weeks for one business: three to five pillars, a balanced mix of formats, every piece with its hook, visual and caption, key dates, and production in batches with one price per batch approved before spending. Use when: \"armame el contenido del mes\", \"un calendario para Instagram\", \"qué publico esta semana\", \"plan a month of posts\", \"a content calendar for my shop\". NOT for: one post (use social-post); one carousel (use social-carousel); a paid campaign with variants (use static-ads-campaign); advice with nothing to produce (use social-playbook)."
version: 1.0.0
---

# Content calendar

Two to four weeks of posts for one business, planned so each piece has a reason to exist, and produced in batches the user approves. The plan is free; every batch is priced before it runs.

## Ask (two at most, only if unknown)
1. The goal of the period: more orders, more visits to the place, a launch, or keeping the account alive.
2. How many posts a week they can really keep up (recommend three).
Dates, offers and launches inside the period: ask once, together with the goal. Everything else you read or infer.

## Read first
- The brand: `brands_list`, then `brand_get`. Not saved: skill `brand-read`.
- What they already publish and what works for them: skill `profile-audit` when there is a profile to look at.

## Build the plan
- Pillars: three to five, with shares (skill `social-playbook`). Tie each to the goal.
- Mix of formats across a week: one video, one carousel or tip, one product or proof image is a good base for three posts.
- Key dates: the user's own (launch, anniversary, sale) first; calendar dates only when they fit the business. Never invent a promotion.
- Each piece has: day, network and format, pillar, the hook (first line or first second), what is shown, text on the image if any, the caption, the hashtags and the call to action.
- Reuse on purpose: a reel's best frame becomes a story; a tip becomes a carousel next week.

## Show it
A table the user can scan on a phone: day, format, idea in six words. Then the detail of the first week only; the rest on request. Ask for changes before producing anything: «¿Arranco con las tres de esta semana?»

## Produce in batches
1. One week at a time, three to five pieces per batch.
2. Each piece goes through `plan` with the idea, the format, the brand's look and the exact text in quotes. Add up the prices and tell the total for the batch: «Las tres piezas de esta semana cuestan N créditos · te quedan M».
3. With their yes, `create` each with its `max_credits`, then `jobs_wait`.
4. Look at every result (`media_view`) against the brand before delivering: colors, text spelled right, the product as it is.
5. Deliver the batch in order of publication, each with its caption and hashtags ready to copy.
Series that must look alike (a weekly tip, a carousel): skill `social-carousel`. Product videos: skill `ecommerce-product-video`.

## Keep it honest
- The calendar is a proposal: the user publishes and schedules it themselves.
- No invented testimonials, numbers or awards. Proof posts use what the user gives.
- A plan they cannot keep is a bad plan: fewer, better pieces.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- Read before asking: `extract_social` on their profile (what they post, how often, what gets answers) and `extract_brand` on their site, plus a photo of each page for the look.
- Show the plan with `show_plan` (one step per piece of the first week) and ask the two questions with `ask_user`.
- One `request_approval` per piece that spends; group the batch's total in your message so the user knows the sum before the first card.
- Product photos for the pieces: `collect_images` or `pick_element` on their store, then `import_to_riftland`.
- Deliver each batch with `show_results`, captions in the chat.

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
