---
name: riftland-ecommerce-product-video
description: "A social-ready promo video of one product, from its page or photo: picks the path (product only, a creator presenting it, or an animated product photo), the format (9:16 by default), the duration, the hook, the call to action and the music, with two questions at most and a quote before spending. Use when: \"un video para vender esto\", \"un reel de este producto\", \"un TikTok para mi tienda\", \"video para historias de este producto\", \"make a product video for Instagram\". NOT for: a creator ad with a script you design in detail (use ugc-video-ad); variants of a video ad that exists (use ad-remix); product photos (use product-photoshoot); a video of an app or a website (use app-promo-video)."
version: 1.0.0
---

# Product video for social media

From the product on screen (a page link or a photo) to a video ready for reels, TikTok, stories or the feed. You choose the path and the format; the user answers two questions at most and approves the price.

## Ask (two at most, only if unknown)
1. «¿Lo presenta una persona o se luce el producto solo?» (recommended: the product alone, cheaper and faster).
2. «¿Dónde lo vas a publicar?» (recommended: reels, TikTok and stories, which share one vertical video).
Everything else is a default you state in one line.

## Pick the path
| Situation | Path | Typical price |
|---|---|---|
| A product page link, the product alone | Skill `product-link-video`: Marketing Studio reads the page and writes scenes | ≈ 150–350 credits |
| A person presents the product | Skill `ugc-video-ad`: a creator on camera with native audio | ≈ 150–450 credits |
| Only a photo, a short and cheap clip | Animate the photo: `plan` with `kind` video and the photo in `references` with `role` `start_frame`, then `create` with the agreed `max_credits` | ≈ 40–150 credits |
| The photo is poor | First a clean product image (skill `product-shots` or `product-photoshoot`), then animate it | add ≈ 20–60 credits |

Read the product first: `products_add` with `url` (name, price, images). If it reads wrong or thin, fix it with `manual` and real photos. Studio ids (formats, templates, hooks) come from `marketing_studio_catalog`.

## Defaults
- Format: 9:16 for reels, TikTok and stories; 1:1 for the feed; 16:9 for YouTube or a website. Video has no 4:5.
- Duration: 15 s. Stories ads 8–10 s. More than 20 s only if they ask.
- Language: the user's; rioplatense Spanish when they write that way.
- Audio: music under the whole piece; voice only if a person presents it.

## The piece
- Hook in the first 2 seconds, readable with the sound off: the problem it solves, a surprising detail or the product in action. The product is on screen before second 3.
- Middle: one or two benefits, each one shot, short text on screen.
- Close in the last 2 seconds: the product, and a call to action they choose or approve («Pedila hoy», «Link en la bio»). Offers, prices and shipping only if they are true and the user wrote them.
- You write the script and on-screen text (the studio skills say where it goes); keep every fact from the page or the user.

## Spend
- Studio paths: `quote` with `tool` marketing_studio_generate and the same arguments, tell the user «Esto cuesta N créditos · te quedan M», wait for a yes, then `marketing_studio_generate` and `jobs_wait`.
- The animated photo path: the price comes back in `plan`; the agreed amount goes in `max_credits`.
- Not enough credits: offer the animated photo path or a shorter video, and the link to buy credits.

## Deliver
Watch it before delivering (`media_view`): the product looks like the real one, the text reads, the close is there. Then the link, one line (what, credits, balance) and the next steps: the same video in another format, a version with a person, music changes (skill `result-followups`).

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- `extract_product` on the open page gives name, price and full-size images: no need to ask for the link. `get_page_text` brings reviews for the hook (skill `page-to-creative`).
- `collect_images` and `pick_element` when it is unclear which photo to use; `import_to_riftland` to turn the chosen ones into ids.
- Ask the two questions with `ask_user` (one at a time, recommended option first); show the path and its steps with `show_plan`.
- Before any paid call: `quote`, then `request_approval` with the quote (and the cheaper path as the alternative). The user presses «Generar».
- Deliver with `show_results`.

## Go deeper
Free to read, no credits. Open only what this request needs: call `guide` with `topic` set to the ref, or, when the skill is installed from the repository, open the file named after it.
- `technique:image-to-video`: Image to video. File: `riftland-prompting/references/technique-image-to-video.md`
- `technique:product-photography`: Product photography looks. File: `riftland-prompting/references/technique-product-photography.md`
- `workflow:product-to-ad`: Product photo to product photos to a video ad. File: `riftland-workflows/references/workflow-product-to-ad.md`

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
