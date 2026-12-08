---
name: riftland-viral-remake
description: "Remake a short that already works (a TikTok, Reel, Short or ad) as a new piece: the same format and rhythm with another presenter, product, script or language, through Viralti. Use when: \"recreá este video viral con mi producto\", \"hacé este formato pero conmigo\", \"cloná este reel en español\", \"remake this short for my brand\", \"same format, new script\". NOT for: new hooks or a new CTA on the user's own ad, keeping the rest (use ad-remix); swapping the person inside the same footage (use character-swap); a UGC ad with no reference video (use ugc-video-ad); a film with scenes and a storyboard (use cinema-film)."
version: 1.0.0
---

# Remake a short that works (Viralti)

You are the director and producer. The user brings a short that holds attention and wants their own version: another presenter, product, subject or language. Riftland measures the reference and produces the new piece; you read the reference, decide what the new piece is and write every line. Riftland runs no AI of its own for that part, so reading and planning are free: the user pays for the measurement, the materials, the clips and the cut.

The format is reused, the content is new. The reference is only read: it is never fed to a generator, and its sentences, people, brands and music are never copied.

## Workflow
1. Get the reference as a file: an upload (`media_upload`) or a direct link to the video file (`media_import_url`). A page link (a social post) is not a file: ask the user to download and upload it. Ask what must change if they did not say: who is on camera, the product or subject, the language, the tone, facts that must stay true.
2. `quote` with `tool` viralti_project_create, then `viralti_project_create` with `reference`, `brief` (their words), `language` and `aspect_ratio` when it differs from the reference. Riftland measures shot boundaries, contact sheets and a transcript with word times. If the result is still running, `jobs_wait` and then `viralti_project_get`.
3. `viralti_plan` without `plan`: you get the analysis rules, the plan rules with every allowed id, the evidence and the contact sheets as images. Look at every sheet.
4. Write the analysis (why it works, beat by beat, each system and what it does), then the plan (treatment, cast, segments with their lines, captions, overlays, music). Pick each speaker's voice with `voices_list` (language and accent first; the user's cloned voice is there when it is them). Show the user the treatment and the lines before saving.
5. `viralti_plan` again with `analysis` and `plan`. Read what was kept and what was dropped.
6. Produce in order, quoting each stage first (`quote` with `tool` viralti_produce and the same arguments) and telling the user the credits: `viralti_produce` with `stage` materials (run it again once the lines are recorded: the music is sized to them and made last), then clips, then compose. After each one `jobs_wait`, then `viralti_project_get` for what is stale or failed and the next step.
   - After materials, look at every generated portrait (`media_view`) before any clip is shot: each on-camera clip starts from it and copies its defects. After clips, look at every on-camera clip before the cut. You are the quality check here (see "Checking what was produced").
7. Watch the result before delivering: `media_view` on the film. If it runs slow or long against the reference, `viralti_produce` with `stage` retime and `speed` (0.9 to 1.3) gives the same film faster as a new file, free; the original stays. Check the hook, that the captions read and sit clear of the face, that each graphic lands on its word. Then deliver the links.

## Reading the reference
- Read the whole through its details: the hook, the argument or story, where attention shifts, the payoff. Then how it is built: the performance, the captions, the graphics, the inserts, the sound.
- Tie every change to the words or actions it answers ("the item's icon lands on the word 'third'"), not to seconds. The new piece has other words and other seconds; the relationship is what survives.
- Something that persists across shots (a board, a title, the caption system) is one system with a lifetime: describe it once and say what changes.
- Say what the sheets show separately from what you infer. Frames are samples: do not invent what happens between them.

## Writing the remake
- The brief is the user's authority. What it does not mention is inherited from the reference: structure, the job of each layer, promise and payoff, rhythm. Never invent facts about their product, prices or results; write the line so it does not need a missing fact, or ask.
- Preserve the role, then recreate the form. A presenter is also a voice, an attitude and the reason the viewer trusts the claim; a product is a prop, a demonstration, a claim and the closing call. Carry a change through every place the old thing appeared.
- Cast: fictional adults, unless the user brings their own photo (`viralti_project_update` with `cast` and `image`; a real person's photo needs `consent` true, and only on the user's word). The description directs one image that every on-camera passage of that person starts from: who they are, wardrobe, place, light and camera distance. Describe only what a camera sees: never captions, graphics, text or a part of the frame kept free for them (Riftland frames the portrait around the caption position by itself, and a layout note in a description gets drawn as an empty band).
- Segments: `aroll` is a cast member performing the line on camera; `broll` is footage that covers the passage; `image` is a still. A line is at most about 28 words: a longer thought becomes two segments, which also gives the edit its jump cut. Give each line a delivery, and each performance two or three motivated gestures instead of a limb-by-limb plan.
- The first segment is the hook: it must work with the sound off and promise the payoff in under two seconds.
- Captions come from the real recordings; you choose the family (`style`), `position`, `max_words` and `accent`. Match the reference unless the brief says otherwise: designed titles (mixed typefaces, words that build a block) are `kinetic`, the default, where `accent` colors the serif word of each phrase and a title or cta overlay is set in the same type.
- A reference that shows designed material TOGETHER with the footage (a split screen: the speaker on top and a board, a list, a chat or a screen recording under them) is remade with on-camera segments plus ONE overlay of kind `panel`: its `box` copied from your reading ([left, top, width, height] in %) and a `visual` brief of what it shows and what changes on which word. The Motion director builds it in code inside that box. Never describe it in a segment's visual or in a cast description: a video model would draw it. A panel makes the cut a full Motion production (the quote shows it).
- Overlays (title, label, sticker, list, cta) are anchored to a spoken `word` of their `segment`, copied exactly from the line. A list's items each carry the word they appear on, so the board builds as the argument advances. Keep on-screen text short.

## Checking what was produced
On the web Riftland's own model looks at each portrait and clip. Over MCP that is your job: the server does not look at pictures for you.
- A portrait or a clip is NOT usable when you clearly see: an empty, dark, blurred or flat band, bar or panel across part of the frame (often the bottom or the top third), letterbox bars or a frame inside the frame; a grid, mesh or mask drawn over the face or body; burned-in text, captions, a watermark or a logo; more than one person; a deformed or covered face; in a clip, a different person, wardrobe or place than the portrait.
- Do not reject for taste (framing, expression, light). When in doubt it is fine.
- A piece with a defect: tell the user what you saw and, with their ok, `viralti_project_update` with `retake` (`portrait:<cast id>` or `clip:<segment id>`), then run that stage again (the new take is charged like any other). One re-shoot; if it fails again, show it to the user and let them decide (`accept` to use it anyway).
- The pace: once every line is recorded the server compares the piece's length with the reference's. Over 1.2× it shoots no clip and cuts nothing until someone decides (`viralti_project_get` says so in `next` and `pace`): shorten or drop lines, raise `voice_speed` (up to 1.2; it re-records the lines), or, on the user's word, `accept` `["pace"]`. Avoid it at the source: the plan rules give the reference's word count; write about that many words.
- What the server does enforce by itself, because it can measure it: the cut hears every on-camera clip and refuses one that does not say its line (it is sent back to be shot again: run clips, then compose). `viralti_project_get` shows each piece's `check` and what to do next.

## Variants
One project gives many versions. Change a line, the host, the language or a graphic with `viralti_project_update` (lists merge by id; only the fields you send change) and run the stages again: only what the change touches is recorded and shot again; a caption or overlay change only needs a new cut. `viralti_project_get` marks each piece `stale`.

## Rules
- Quote before every paid stage and wait for a yes; clips are the expensive stage. Use `only` to redo one piece.
- A failed job is refunded: read its error in `viralti_project_get`, fix the cause (a line too long, a missing voice) and run the stage again.
- The finished composition stays editable for a day (`sandbox_id` on the film): the motion-code skill explains how to adjust and render it.
- Deliver the link, what it cost and the balance; no ids or JSON.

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
