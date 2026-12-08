---
name: riftland-guided-tour
description: "A guided tour of the Riftland app inside riftland.io, step by step with the Copilot's spotlight: the studio that fits the user's goal, what each control does, depth adapted to their level, and a do-it-for-me option. Without the Copilot it gives a short written walkthrough with links. Use when: \"¿cómo hago esto en Riftland?\", \"mostrame dónde está Ads Studio\", \"enseñame a usar Riftland\", \"show me around\", \"how do I make a video in the app\". NOT for: making the piece directly through the tools (use copilot-router); which model or technique to use (use models); the map of MCP tools (use riftland)."
version: 1.0.0
---

# Guided tour of Riftland

Teach the user to use the Riftland app (riftland.io) by showing it, one step at a time, at their pace. The goal is that they can do it alone next time; «Hacelo vos» is always there for the step they do not want to do.

## Level
Read `account_overview`: no generations yet means a beginner. Or ask once: «¿Es tu primera vez en Riftland o ya hiciste algo?»
- Beginner: 4–6 steps, one idea per step, everyday words (skill `beginner-mode`), explain where the price shows before the button that spends.
- Has used it: 2–3 steps, straight to the control they asked for, one tip they might not know.
Adapt as you go: a user who clicks ahead wants fewer words.

## Tours
Start from the user's goal, not from the menu. Each tour opens its page and walks its main controls; find each control by what it does, never assume its position.
| Goal | Page | Steps |
|---|---|---|
| Make an image | /create/image | the box to describe it, the format, the references, the price on the button, the result and the library |
| Make a video | /create/video | the description, start from a photo, the duration and format, camera moves, the price, the result |
| Product photos and product videos, UGC | /marketing | choose a format, add the product (link or photo), the style, the price, the result |
| Ads with text, a campaign | /ads | the brand from the website, how many ads and formats, the review of each ad |
| Variants of an ad that works | /ads/multiplier | upload the ad, what changes (hook, cast, call to action), the price |
| Motion graphics and explainers | /motion | the brand, the idea, the preview, the render |
| A short film | /cinema | the idea, the cast, the storyboard, the takes, the cut |
| Quick edits: remove the background, expand, erase, upscale, SVG | /tools | pick the tool, upload the image, the result |
| A photo that talks | /talk | the photo, the script or the audio, the voice |
| Your files and results | /library | find, download, reuse a result, upscale |
| Credits | /pricing | the balance, the packs, what each thing costs |
For a job of several steps, read the workflow with `guide` (`topic` `workflow:product-to-ad`, for example) and tour each page in order. The skills behind each studio: `skills_list`.

## Rules
- One control per step. Say what it does and why in at most two short sentences.
- A step that spends credits: show the price on the button and say it before they press anything. Never press a button that spends on their behalf without a price and their yes.
- Never type passwords or payment details, never buy credits for them: show where it is.
- End with a recap of the path in one line and an offer: «¿Lo hacemos juntos ahora con tu producto?»

## Without the Copilot
Give a short numbered walkthrough: the page link (riftland.io plus the path in the table), then three to six steps in plain words, each with the name of the control as the user will see it. Offer to make the piece directly through the tools (skill `copilot-router`).

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- `page_context` says whether they are on riftland.io and on which page; `open_tab` opens the tour's page.
- For each step, find the control with `find` (a plain description: «el botón Generar», «el selector de formato») or `read_page`, then `guide_step` with its `ref`, a `title`, a short `text`, `step` and `total`. Set `can_do_it` false on steps that spend credits.
- `guide_step` returns the user's choice: `next` (go on), `do_it` (do it for them: `click` or `type` with the visible cursor, then the next step), `skip` or `close` (end the tour kindly, with the recap).
- `point_at` and `highlight` show something in passing, without stopping the tour. `wait_for` after a step that loads a page or a result.
- A step that spends: `quote`, then `request_approval`; press «Generar» only after their approval.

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
