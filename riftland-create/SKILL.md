---
name: riftland-create
description: "Default entry for any make-me-X request: pick the model from Riftland's shortlist (models_explore list), write the prompt yourself, then generate_image / generate_video within the budget the user agreed to; the prompt reaches the model as written. Use when: \"make me an image of…\", \"haceme una foto de…\", \"un reel para Instagram\", \"un póster\", \"cambiá solo el fondo\". NOT for: brand product images by intent (use product-photoshoot); YouTube thumbnails (use youtube-thumbnail); UGC or creator ads (use ugc-video-ad); ad campaigns (use static-ads-campaign); short films (use cinema-film); motion graphics (use motion-graphics-promo); a talking presenter (use talking-avatar); a business post with caption and hashtags (use social-post); a follow-up on a delivered result (use result-followups)."
version: 1.0.0
---

# Create an image or video

The default for any "make me X": an image, a video, a reel, a poster, a product photo, a cinematic shot, a logo. You pick the model from Riftland's shortlist, write the prompt, set the parameters, generate, wait and deliver. The prompt reaches the model exactly as you wrote it: Riftland does not rewrite it. Tools: `models_explore` (free), `generate_image` and `generate_video` (spend credits), `jobs_wait`.

## Recipe
0. **A ready recipe?** Product shots (hero, white packshot, flat lay, splash, lifestyle, luxury, in-hand, on-model, marketplace infographic), product videos (360° spin, push-in, orbit, splash, float loop), pro headshot, editorial portrait, character sheet, creature transformation, YouTube thumbnail and event poster have tested recipes: `recipes` lists them and `recipes` with `id` gives the exact calls. Follow it as given: pass `prompt` as `{ref: "recipe:<id>#<n>"}` (plus `add` with the details it asks for) and keep its model and parameters. Otherwise go on.
1. **Model.** If the user named a model, use it. Otherwise `models_explore` with `action: "list"` and `kind` `image` or `video`: the shortlist comes first. Use the first model (the default) unless another entry's `purpose` fits the request. Keep that model for follow-ups of the same series. Don't downgrade because another model looks simpler or cheaper; only when the user asks for cheaper or faster. **Video: offer MAGI-2.** It is Riftland's best value for video: native sound (dialogue with lip-sync, effects, music) at 1080p, 4–30 s, start/end frames and image, video and audio references, for about a third of the default model at 720p and an eighth of it at 1080p (slower renders). Whenever the user wants 1080p, a take longer than 15 s, several clips or variants, or mentions budget, tell them the MAGI-2 price next to the default's (`quote` on the default shows it as `cheaper_alternative`) and use MAGI-2 on their yes.
2. **Parameters.** Set them from the request, never in the prose: `aspect_ratio` for the use (4:5 feed post, 9:16 story/reel/TikTok, 16:9 YouTube or web, 1:1 otherwise), `count` for variants, and the model's options (`models_explore` `get`): `quality` `high` and `size` `2K` on GPT Image 2.6 for a final piece, `output_format` `svg`/`gif`, `transparent_background`. Video: `duration` (default 5), `resolution` (default 720p; 1080p for a final cut), `audio` (default on), `start_image` / `end_image` or `reference_images`.
3. **Prompt.** Write it yourself from the user's words (see Prompting): their idea in English prose, nothing they did not ask for; exact words to render stay in their language, in double quotes.
4. **Price.** A budget the user already stated that covers it is a yes. Otherwise, for a video or anything above ~100 credits, `quote` with the same arguments and get the go; then `quote_run` with its `quote_ref` runs exactly that call at that price. Always pass the agreed `max_credits`.
5. **Generate.** `generate_image` (waits and returns the images) or `generate_video` (returns the job id; videos take 1-5 minutes). Several different images or videos (a series of scenes, one product in several setups): one `generate_image_batch` / `generate_video_batch` call with an `index` per request, the same model and settings across the series, and one `max_credits` for the total; `count` is only for variants of one prompt. Wait silently with `jobs_wait` until done.
6. **Deliver** (see Delivery).

## Prompting
Natural descriptive prose, not a list of labels, under about 200 words.
- **Image:** subject and what it does → setting → style or medium ("photorealistic", "editorial photograph", "flat vector illustration") → shot (size, angle, lens look: 35 mm, 85 mm, macro, shallow depth of field) → light (source, direction, quality, time of day) → mood and palette → the intended use (product hero, poster, feed post) so the layout fits. Negatives in positive form ("tack sharp", "clean background").
- **Text on the image:** the exact words in double quotes, where they go and how they look ("a bold white headline \"Nueva colección\" across the top third").
- **Edit of a supplied image** (`reference_images`, first image = the one to edit): describe only what changes and say that everything else stays exactly as it is. Each accepted result is the source of the next edit.
- **Video:** subject → one clear action over the clip → setting → camera (shot size, then at most one move per shot) → light and mood → sound last (ambience, effects, music; dialogue in double quotes with who says it). From a `start_image`, describe only the motion and the camera. Several shots in one Seedance take: one short paragraph per shot, in order.
- **References in video:** name them by position (@Image1, @Video1, @Audio1) and say what each is for.
- A model's card (`guide` with `topic` `model:<id>`) has its own syntax and pitfalls: read it the first time you prompt a model, and when a result came out wrong (`guide` with `for`).

## Rules
**Questions.** Ask only what you can't infer, at most 4, each with labeled options, and skip what the conversation answers. Default the rest and say your defaults in one line.

**Spending.** Never generate without a `max_credits` the user agreed to in this conversation (a standing budget they stated counts). A price above it spends nothing: show the price and ask; never raise it on your own.

**Studios do it better.** An ad campaign, a UGC video with a creator, a short film with several scenes, a talking presenter or motion graphics: load that studio's skill with `skill_get` instead (`static-ads-campaign`, `ugc-video-ad`, `cinema-film`, `talking-avatar`, `motion-graphics-promo`). Motion transfer, or a character or object swap in a clip: skill `character-swap`.

**Skills on top of this one.** A YouTube thumbnail is `youtube-thumbnail` (concepts first), product images by intent are `product-photoshoot`, a series with one look is `social-carousel`. Load that skill with `skill_get` instead of improvising.

**Riftland's director (optional).** `plan` and `create` (or `prompt_mode: "auto"` on the generate tools) let Riftland pick the model and rewrite the prompt. Use them only when the user asks Riftland to decide, or for "change only X" on an earlier image: `create` with `change_of` set to its id (`job_…`, `job_…#2`, `ast_…`) and `request` set to only the change.

**Delivery.** The result URLs and one summary line: what was made, the credits charged, the balance ("Listo: 2 fotos de tu café, 38 créditos, saldo 272."). No ids, no JSON and no prompt unless the user asks. Reply in the user's language. Polling is silent.

**Retries.** A failed generation is retried at most once, and only when the error says it is transient. A result that came out wrong: read the model's card and rewrite the prompt (one change at a time), don't resend the same one.

## Reading `model_notes` and `next_steps`
A result that the server had to change carries `adjustments` (a duration snapped to one the model renders, an aspect ratio moved to the nearest, sound dropped on a silent model): mention one that matters to the user and keep it in mind for the next call.
A result of `generate_image` or `generate_video` carries `model_notes` for the model it ran on: `why` (what the model is for), `prompting` (two or three hints for asking it), `limits` (what matters for this request) and `card` (a ref that `guide` opens with `topic`). Read them before you change the prompt, the model or the format for the next round: follow the hints in your next prompt, and do not change the model unless a shortlist purpose says so.
`next_steps` are workflows worth offering once the result is in (each has `ref`, `title` and `why`). Offer one in a line when it helps; to run it, call `guide` with `topic` set to its `ref` (skill `workflows`). `guide` is free and also reads a model's card (skill `models`) or a technique when a result went wrong (skill `prompting`).

## Errors and fixes
| The error says | Do |
|---|---|
| "No te alcanzan los créditos." | Don't retry. Give the balance and the buy link (`account_overview`) and offer a cheaper ask: fewer images, a shorter or 720p video, no sound. |
| "Este trabajo cuesta N créditos y tu tope (max_credits) es M" | Nothing was spent. Show the price and ask; offer something cheaper. |
| "No podemos generar…" (blocked content) | Don't rephrase to get around it. Tell the user and offer a different idea. |
| A model refuses an option or a reference count | Read `models_explore` `get` for that model and fix the call, or take the next shortlist model whose purpose fits. |
| Anything else | Retry once if it says it is temporary; otherwise show it as it is. |

## Next
Offer one next step when it helps: a variation, a bigger version (`upscale_media`), another format, a video from the image (`generate_video` with it as `start_image`).

## Go deeper
Free to read, no credits. Open only what this request needs: call `guide` with `topic` set to the ref, or, when the skill is installed from the repository, open the file named after it.
- `technique:image-prompting`: Prompting an image. File: `riftland-prompting/references/technique-image-prompting.md`
- `technique:video-prompting`: Prompting a video. File: `riftland-prompting/references/technique-video-prompting.md`
- `technique:editing-and-changes`: Editing and changing a result. File: `riftland-prompting/references/technique-editing-and-changes.md`
- `technique:troubleshooting`: Troubleshooting: what went wrong and what to change. File: `riftland-prompting/references/technique-troubleshooting.md`
- `workflow:image-to-video`: Image to video. File: `riftland-workflows/references/workflow-image-to-video.md`
- `workflow:change-chain-and-upscale`: Change chain, then upscale. File: `riftland-workflows/references/workflow-change-chain-and-upscale.md`
- Which model fits what: skill `models` (when installed from the repository: `riftland-models/references/models-index.md`).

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
