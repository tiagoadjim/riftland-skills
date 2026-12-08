---
name: riftland-social-playbook
description: "The craft of social media content, per network: formats and safe zones for Instagram, TikTok, Facebook, LinkedIn, YouTube, Pinterest and X, hook patterns for the first second, caption structure, hashtags, content pillars, posting rhythm and the mistakes that sink a piece. Use when: \"¿qué publico?\", \"¿qué formato va para reels?\", \"escribime un caption\", \"qué hashtags uso\", \"ideas para mi Instagram\", \"what should I post\", \"write a caption for this\". NOT for: making one post (use social-post); a month of posts (use content-calendar); reviewing an existing profile (use profile-audit); a paid ad campaign (use static-ads-campaign)."
version: 1.0.0
---

# What works on each network

The working knowledge of someone who publishes for small businesses every day. Use it to answer «¿qué publico?», to choose a format, to write the caption, and to judge a piece before it goes out. Recommendations here are craft, not promises: never tell a user a post will go viral.

## Formats and safe zones
| Network and place | Format | Notes |
|---|---|---|
| Instagram feed | 4:5 image or carousel | The grid crops to 3:4: keep the subject and any text inside the central 4:5 |
| Instagram stories | 9:16 | Leave the top 14 % and the bottom 20 % free of text: the interface covers them |
| Instagram reels | 9:16 video | Text in the center band; a cover that also reads cropped to the grid |
| TikTok | 9:16 video | Right side and bottom are covered by buttons and the caption; text sits center left |
| Facebook feed | 4:5 or 1:1 | An older and more local audience; clear text, direct offers |
| LinkedIn | 4:5 or 1:1 image, document carousels | First two lines of the text carry the post; no hashtag walls |
| YouTube | 16:9 video and thumbnail; Shorts 9:16 | The thumbnail and the title do half the work (skill `youtube-thumbnail`) |
| Pinterest | 2:3 | Vertical, text on the image welcome, evergreen ideas |
| X | 16:9 or 1:1 image | The text is the post; the image supports it |
| WhatsApp status and catalog | 9:16 status, 1:1 catalog | Short, direct, with the price when the user gives it |
Video has no 4:5 in Riftland: a feed video goes 1:1 or 9:16.

## The first second
A piece is judged before the viewer decides to stay. Open with one of these, in the customer's words:
- The problem: «¿Se te arruga todo en la valija?»
- The result first, then how: the finished cake, then the process.
- A number or a fact: «3 errores al regar tus plantas».
- Something that should not be there: the product in an odd place, an unexpected scale.
- A direct call to who it is for: «Si tenés un perro que tira de la correa…»
- Movement in frame from frame one. Never open on a logo or a still title.

## Content pillars
A profile that only sells gets ignored. Balance three to five pillars; a healthy mix for a small business:
| Pillar | Share | Examples |
|---|---|---|
| Show the product or service | 30 % | In use, details, before and after, what is new |
| Teach or help | 25 % | Tips, how to choose, mistakes to avoid, answers to real questions |
| Behind the scenes | 20 % | Process, the team, the place, how it is made |
| Proof | 15 % | Reviews, customers using it, results, press |
| Sell directly | 10 % | Offer, launch, last units, how to buy |

## Captions
- Line one stops the scroll and stands alone: only that line shows before «más».
- Body: one to three short lines that add what the image does not say. One idea.
- Call to action: one, concrete and easy («Escribinos por mensaje», «Guardalo para tu próxima compra», «Reservá en el link de la bio»). Asking for a save or a share works better than asking for a like.
- Voice: the business's own. «Vos» for a rioplatense brand. No shouting capitals, at most one or two emojis if the brand uses them.
- Length: short for a product, longer for a story or a tip. LinkedIn takes longer text; TikTok and reels take one line.
- Offer one alternative, never five.

## Hashtags
- Three to eight, at the end. Mix: the brand, the category, the place, the occasion.
- Specific beats big: #PanaderíaPalermo over #food. A tag nobody searches is decoration.
- No banned, misleading or unrelated trending tags. On LinkedIn and X, one to three. On TikTok, three to five.

## Rhythm
- Constant beats intense: three good posts a week every week, over ten in one week and silence after.
- Stories carry the daily life; the feed carries what should last; reels and TikTok reach new people.
- Reuse: one idea becomes a reel, a carousel, three stories and a status. Offer the other formats after every result (skill `result-followups`).
- The best hour is when their own audience is active: their statistics know it, a general table does not.

## Before it goes out
- Does it read with the sound off and at phone size?
- Is the hook in the first second and the product on screen before second three?
- One idea, one action asked?
- Text on the image: six words at most, exact spelling, inside the safe zone.
- Prices, dates and claims: only the user's own.
- Would it be recognized as this brand without the logo?

## Make the pieces
An image or a video: `plan` with the user's words plus the format and the brand's look, then `create` with the `max_credits` they agreed to. The same piece in another format: `edit_image` with `action` expand, or a new `plan` with the first as a reference. One post with its caption: skill `social-post`. A month: skill `content-calendar`.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- With the business's profile open, read it before advising: `extract_social` for bio, counts and recent posts, and a photo of the grid for the look. Advice that names what they already publish is worth far more than general advice.
- Their website open instead: `extract_brand` for the look and the voice.
- Offer two or three concrete ideas as choices with `ask_user`, the recommended one first.
- Deliver the piece with `show_results` and the caption and hashtags in the chat, ready to copy.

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
