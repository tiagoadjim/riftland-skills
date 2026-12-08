---
name: riftland-brand-read
description: "Read a business's brand from its website or social profile into a working brand sheet: colors by role, typefaces, photo style, layout habits, voice, audience, offer, and the don'ts, each backed by something seen on the page; then save it as a brand kit and use it in every piece. Use when: \"leé mi marca\", \"mirá mi página y decime cómo es mi marca\", \"que se parezca a mi marca\", \"usá mis colores\", \"read my brand\", \"match my brand style\". NOT for: setting up the kit from a URL with no analysis (use brand-kit); a post once the brand is known (use social-post); a review of a social profile's content (use profile-audit); raw material from a product page (use page-to-creative)."
version: 1.0.0
---

# Read a brand in depth

A piece looks like the business only when the brand was read properly first. Reading a brand is observation, not guessing: every line of the sheet points at something seen on the site or the profile. Twenty minutes of generic advice is worth less than four exact observations.

## Where to read
- Check `brands_list` first: a saved kit (`brand_get`) may already hold most of it. Read it, then look for what it misses.
- The website is the best source for logo, colors and type. The social profile is the best source for photo style, voice and what the audience answers to. Read both when both exist.
- No link: ask for the website or the main profile. One link is enough to start.

## The sheet
Fill every line with what you saw, and say where you saw it.

| Line | What to look for |
|---|---|
| Name and promise | The name as written (capitals, accents) and the one sentence the home page leads with |
| Logo | Wordmark, symbol or both; its color on light and on dark; where it sits |
| Colors by role | Background, text, one primary (buttons, links, highlights), one or two accents. Name each in plain words plus its hex. A color that appears once is not a brand color |
| Type | The heading typeface and the body typeface: serif or sans, weight, upper or lower case, tight or airy |
| Photo style | Light (natural, studio, flash), background (clean, in context), people or no people, distance, color temperature, how polished |
| Layout habits | Lots of air or dense, centered or aligned left, rounded or square corners, borders, shadows, patterns |
| Voice | Formal or close, «vos», «tú» or «usted», sentence length, humor, emojis, words they repeat, how they ask for the sale |
| Audience | Who the copy and the photos talk to: age, moment, what they care about |
| Offer | What they sell, the price range, what makes it different in their own words |
| Don'ts | What the brand never does: stock-photo smiles, neon colors, shouting capitals, discounts |

## Method
1. Read the structure first: name, logo, colors, type, calls to action, links.
2. Then look at the page itself. Colors in the code and colors on the screen often differ: what is seen wins. Photo style and layout only exist in what is seen.
3. Read the words: the headline, two or three paragraphs, the buttons, the menu. The voice is in the small texts.
4. Cross the two readings and drop what only one of them supports.
5. Write the sheet. Two or three lines per row at most; plain words, no design jargon unless the user uses it.

## Tell the user
Open with the three or four observations that matter most, in their language, then the sheet. Example: «Tu marca es cálida y artesanal: fondo crema, verde oliva en los botones, una serif fina en los títulos y fotos con luz de ventana, siempre con manos en cuadro. Hablás de vos y cerrás con una invitación, nunca con una oferta.» Ask one thing only if it changes the work: «¿Esto es así, o hay algo que quieras cambiar de cómo se ve hoy?»

## Save it and use it
- Save the kit once: `brand_create` with the site `url` (about a minute, free). Correct what the automatic reading got wrong with `brand_update`: the palette order, the tone line, the logo.
- From then on, every request to `plan` carries the sheet in words: the colors with their role, the type's character, the photo style and the voice. «Con mi marca» alone tells an image model nothing; «fondo crema, verde oliva en los acentos, luz de ventana, manos en cuadro» does.
- Look at the first result (`media_view`) against the sheet before delivering it: right colors, right mood, the logo untouched.

## Mistakes to avoid
- Listing every color on the page. A brand has one primary and one or two accents; the rest are neutrals.
- Calling a font by a wrong name. If you are not sure of the name, describe it.
- Reading a template as the brand: a default store theme with no changes means the brand is in the photos and the words, not in the layout.
- Recreating the logo. Use the user's file as it is, never a redrawn version.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- With the site open, call `extract_brand` and take a photo of the page at the same time (the page photo tool, uncropped). The first returns name, logo candidates, colors by role, fonts, calls to action, menu, what they sell and social links; the photo shows what is really on screen.
- Scroll once or twice and photograph again: the first screen is the hero, the brand's habits show further down (product grid, footer).
- On a social profile, `extract_social` returns bio, counts and the recent posts with captions; photograph the grid to judge the photo style.
- The brand's other home (the Instagram linked from the site, or the site linked from the bio) opens in a new tab; read it there and come back to the user's tab.
- Photos worth keeping as references: `collect_images`, then `import_to_riftland`.
- Show the summary in the chat, confirm with `ask_user` only if something is in doubt, and offer to save the kit.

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
