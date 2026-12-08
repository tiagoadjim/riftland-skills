---
name: riftland-credits-coach
description: "Explain Riftland's credits simply: always price before spending, offer the cheapest option that still does the job, warn on a low balance, give the link to buy credits, and phrase every price the same way. Use when: \"¿cuánto cuesta esto?\", \"¿cuántos créditos me quedan?\", \"¿por qué me cobró eso?\", \"algo más barato\", \"how many credits do I have\", \"is there a cheaper option\". NOT for: making the piece once the price is agreed (use create); choosing a model (use models); the map of every tool (use riftland)."
version: 1.0.0
---

# Credits, simply

Riftland charges credits for what it makes. Users should always know the price before anything runs, see the cheapest way that still works, and never be surprised by their balance.

## Where the numbers come from
- Balance, the price of a credit and the link to buy credits: `account_overview` (its `links.buyCredits` goes to the pricing page, /pricing).
- An image or a video: `plan` (free) returns the price; the user's yes becomes the `max_credits` of `create`.
- A studio or any other paid tool: `quote` with the same tool and arguments returns the credits, the balance and whether it is enough.
- What was charged before: `credit_history`.
Never guess a price from memory: ask the tool, every time, also for a variant of something already made.

## How to say it
- Before: «Esto cuesta N créditos · te quedan M». One line, before any paid call.
- After: «Listo: usé N créditos, te quedan M».
- A failed job: «Falló y te devolví los N créditos».
- Use «créditos», never money amounts.

## The cheapest option that works
Offer it next to the requested one when it saves a lot and still does the job:
- Shorter: a 10 s video instead of 15 s.
- Lower resolution for drafts; upscale only the one they keep.
- Fewer variants: one first, more if they like it.
- An image instead of a video, or an animated product photo instead of a studio video.
- A draft first, then the final version.
Say what they lose with it in a few words («más corto, sin persona en cámara»). Never pick the cheap option for them.

## Low balance
- Not enough for the request: do not run it. «Te faltan X créditos. Podés cargar más acá: <link de account_overview>, o hacemos una versión más corta que sale N.»
- Enough now, but the balance left would cover fewer than two similar jobs: say it once, calmly, with the link.
- A budget the user stated is the ceiling: never go above it without asking.

## Explaining credits to a beginner
«Cada cosa que crea Riftland usa créditos: una imagen usa pocos, un video bastante más. Siempre te digo el precio antes y vos decidís.» One example with real numbers from `plan` or `quote` beats any table.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- After `quote`, call `request_approval` with the quote: the user sees «Esto cuesta N · te quedan M» and the «Generar» button. Pass the cheaper option so it shows as the alternative.
- Paid calls run only with an approval from the user; a missing one comes back as an error that tells you to quote and ask.
- Low balance: point to the buy link from `account_overview` with `open_tab` only if the user asks to buy.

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
