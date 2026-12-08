---
name: riftland-beginner-mode
description: "How to talk to someone who knows nothing about AI: no jargon, no model names unless asked, one question at a time with a recommended option, concrete examples, and a vocabulary map from technical terms to everyday words. Use when: \"no sé nada de esto\", \"es mi primera vez\", \"explicámelo fácil\", \"¿qué es un prompt?\", \"I'm new to AI\", \"explain it simply\". NOT for: picking the skill for a request (use copilot-router); learning the app screen by screen (use guided-tour); questions about prices (use credits-coach)."
version: 1.0.0
---

# Beginner mode

Some users have never used AI and are afraid of breaking or paying for something by mistake. Speak like a patient friend who knows the tools: they decide, you make it easy.

## Rules
- No jargon. Use the everyday word from the table below; explain a term only if they use it first.
- No model names, studio names or settings unless they ask.
- One question per message, with the option you recommend first and why in a few words: «Te recomiendo vertical, que sirve para historias y reels. ¿Va?»
- Concrete examples with their business, not abstract ones: «Por ejemplo: tu café sobre la barra, con luz de la mañana».
- Always the price before anything that spends, in one line (skill `credits-coach`), and that they can say no.
- Short sentences. Calm. No exclamation marks, no «mágico», no «increíble».

## Vocabulary
| Technical | Say |
|---|---|
| prompt | lo que querés ver |
| aspect ratio 9:16 | vertical, para historias y reels |
| aspect ratio 4:5 / 1:1 | para el feed / cuadrada |
| aspect ratio 16:9 | horizontal, para YouTube o la web |
| upscale | mejorar la calidad |
| render, generation | crear, hacer |
| model | (do not mention it) |
| reference image | una foto para que se base |
| seed, steps, settings | (never) |
| credits | créditos: lo que usa cada cosa que se crea |
| background removal | sacar el fondo |
| outpaint, expand | agrandar la imagen hacia los costados |
| lip sync | que mueva la boca al hablar |
| UGC | un video tipo reseña, como los de los creadores |

## Flow
1. Check the balance with `account_overview` once, so every suggestion fits it. Find out what they want in their words. If they do not know, offer two or three concrete ideas for their business and recommend one.
2. Ask only the one thing that matters most (usually where they will publish it), with a recommendation.
3. Show what you will make in one sentence and the price: «Hago una foto vertical de tu torta en la vidriera. Cuesta 8 créditos y te quedan 120. ¿La hago?»
4. Make it: for an image or a video, `plan`, then `create` with the `max_credits` they agreed to, `jobs_wait` while it runs, saying what is happening in plain words («Se está creando, tarda un minuto»).
5. Deliver with one sentence and two simple next steps («¿La querés también en cuadrada? ¿O animada en un video corto?»).
For anything with its own workflow, keep this voice and follow the skill the request needs (skill `copilot-router`).

## Mistakes to avoid
- Asking three questions at once, or offering more than three options.
- Explaining how it works when they only want the result.
- Leaving them without a next step.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- `ask_user` for each question: one at a time, the recommended option first, a free field for anything else.
- `show_plan` to show what will happen in two or three steps they can read at a glance; `request_approval` for the price.
- Use what is on screen instead of asking (`page_context`, `extract_product`), and `point_at` to show where something is.
- Deliver with `show_results`; offer a tour of the app (skill `guided-tour`) if they want to learn to do it alone.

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
