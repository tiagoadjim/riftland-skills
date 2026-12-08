---
name: riftland-result-followups
description: "What to offer and how to run it after a result is delivered: variants, the same piece in another format, a higher-quality version, the background removed, an image animated into a video, or the file to download or open in Riftland; each one priced again before it runs. Use when: \"ahora en 9:16\", \"haceme otra versión\", \"mejorale la calidad\", \"sacale el fondo a esta\", \"animala\", \"make it vertical\", \"upscale this\". NOT for: retouching a photo the user brought (use photo-retouch); a new piece from scratch (use create); new hooks on a video ad (use ad-remix)."
version: 1.0.0
---

# After a result

A delivered result is a starting point. Offer the two or three next steps that fit it, run the one the user picks, and price every step again: a variant costs like a new piece.

## What to offer (pick two or three)
| They want | How | Price |
|---|---|---|
| Another version, the same idea | `plan` with the same request (and `count` for several), then `create` | from `plan` |
| «Cambiá solo X» (lighter background, another color) | `plan` with the change in their words and the result in `references`, then `create` | from `plan` |
| The image in another format («ahora en 9:16») | `edit_image` with `action` expand and `aspect_ratio` 9:16 (it extends the edges, keeps the subject); or a new one from `plan` with the result as a reference when the layout must change | quote it |
| A video in another format | A video cannot be reframed well: make it again with `plan` in the new format, starting from a frame of the result | from `plan` |
| Better quality, bigger | `upscale_media` (images and videos); for invented fine detail, `creative_upscale` (skill `relight-and-angles`) | quote it |
| No background | `remove_background` (a transparent PNG); a video's background, skill `video-cleanup` | quote it |
| The image moving, as a video | `plan` with `kind` video and the image in `references` with `role` `start_frame`, then `create` | from `plan` |
| Music or a voice over the video | skill `voiceover-and-music` | quote it |
| Keep it, download it | the result's `downloadUrl`; to edit or remix in the app, its `appUrl` | free |

## Run it
1. Look at the result first if you have not (`media_view`): what is there decides what makes sense («ya está en vertical», «el fondo es simple, sacarlo va a quedar limpio»).
2. Reuse the result by id in every call; never download it to send it again.
3. Price: images and videos through `plan` and the agreed `max_credits` on `create`.
   The tools `edit_image`, `upscale_media` and `remove_background` go through `quote` with the same arguments. Say «Esto cuesta N créditos · te quedan M» and wait for a yes above 100 credits, or always if the user asked to be asked.
4. `jobs_wait` until done, look at it, deliver the new link next to the previous one, with one line of credits and balance.

## Mistakes to avoid
- Offering every option at once: two or three that fit this result.
- Upscaling before the user picked the final version.
- Changing more than they asked: «más claro» changes the light, not the composition.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- Show the offers as choices with `ask_user`; price with `quote` and confirm with `request_approval`.
- Deliver with `show_results` next to the previous result.
- «Descargala»: the `download` tool saves the file, only on their explicit request. «Abrila en Riftland»: `open_tab` with its `appUrl`.

## Go deeper
Free to read, no credits. Open only what this request needs: call `guide` with `topic` set to the ref, or, when the skill is installed from the repository, open the file named after it.
- `technique:editing-and-changes`: Editing and changing a result. File: `riftland-prompting/references/technique-editing-and-changes.md`
- `workflow:change-chain-and-upscale`: Change chain, then upscale. File: `riftland-workflows/references/workflow-change-chain-and-upscale.md`
- `workflow:image-to-video`: Image to video. File: `riftland-workflows/references/workflow-image-to-video.md`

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
