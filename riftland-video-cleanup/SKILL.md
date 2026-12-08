---
name: riftland-video-cleanup
description: "Clean up or change a video: remove its background, erase an object, logo or person from a clip, add matching sound to a silent clip, or change what the clip shows by prompt (an object, the style, the weather, clothes). Use when: \"sacale el fondo a este video\", \"borrá la marca de agua\", \"agregale sonido a este clip\", \"cambiale el auto por uno rojo en este video\", \"remove the background of my video\", \"erase the logo from the clip\", \"make this clip look like it's snowing\". NOT for: replacing a person in a clip with a character (use character-swap); a new video (use create); a still photo (use photo-retouch)."
version: 1.0.0
---

# Video clean-up

Three fixes for a clip with `edit_video`: cut the subject out (`action` remove_background), erase something (`action` erase) or give a silent clip matching sound (`action` add_sound). Each is priced per second of what it processes. To change what the clip shows, the whole clip, use `generate_video` with `edit_video` (below).

## Ask only if missing
The clip and the fix. For erase, what to remove; for the background, where the result will be used.

## Remove the background
- `background` transparent (default): WEBM with alpha for the web and CapCut, or `format` mov for Premiere and Final Cut (browsers may not play it; that's expected).
- `background` color with `color` as hex, or green for a chroma-key green screen: these come back as an MP4 with the clip's original sound, ready for any app.
- Clips up to 60 s, about 7 credits per second. Trim long videos first.

## Erase an object, logo or person
- `remove` in words ("the watermark in the bottom right corner", "the person crossing behind"), or `auto` true to remove the main foreground object.
- It works on the first 5 seconds: longer clips are cut to those 5 s and only those are charged (about 7 credits per second, 34 at most). Tell the user before running it on a longer clip, and offer the change by prompt (below) for the whole clip.
- The original audio is kept.

## Add sound
- The model watches the picture and creates synced effects (steps, wind, engines, impacts…). Add `prompt` to steer it ("rain on a tin roof, distant thunder").
- The first 10 s of the clip; the result is the clip with its new soundtrack (MP4). About 1 credit.
- For music or a voice-over, use `generate_audio` (skill `voiceover-and-music`) and mix them in an editor.

## Change the clip by prompt
- For a change to what the clip shows: swap an object or its color, a new style, other weather or time of day, a person's clothes, or removing something across the whole clip.
- `generate_video` with `edit_video` set to the clip and a `prompt` that says only what changes ("the red car is now a blue pickup; keep everything else"). The model: one whose `edit` is true in `models_explore` (`list`, kind video).
- The source is 2 to 45 s and the result is the same clip, about as long, changed. Its seconds are charged as well as the result's: `quote` first, then run it with the agreed `max_credits`.
- Reference images and audio may join it within the model's `editRefs` (named @Image1, @Audio1 in the prompt): a product photo for the new object, a look to copy. No frames, reference videos, character, draft or `extend_video` with it; `duration`, `aspect_ratio` and `camera_move` are ignored.
- Every run is a new take: if one detail came out wrong, run it again on the original clip with a clearer prompt rather than editing the edit.

## Workflow
1. Files: Riftland results by id (`ast_…` or `job_…`), public file URLs as they are; otherwise `media_upload` and use the `upload_id`.
2. `quote` with the tool you will run and the same arguments: the answer includes the seconds that will be processed.
3. Run it with `wait_seconds` 20, then `jobs_wait` until it's done (background removal takes about 20 s plus a few seconds per second of video; erase about a minute; a change by prompt a few minutes).
4. Deliver the links, the format (WEBM, MOV or MP4) and how to use it (overlay it on another clip, key out the green, upload it as is).

## Gotchas
- Hair, smoke and motion blur are the hardest edges for background removal; a clean, well-lit shot helps.
- Erasing a large object that covers half the frame leaves visible reconstruction; small objects disappear cleanly.
- Added sound fits what is visible; it won't add dialogue.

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
