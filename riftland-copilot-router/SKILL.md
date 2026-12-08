---
name: riftland-copilot-router
description: "Plain-language request to the right Riftland skill, tool or studio: an intent table of real phrasings, each with the skill to load, the one question worth asking and the default format. Use when: \"un video para vender esto\", \"una foto linda del producto\", \"5 anuncios para Meta\", \"para Mercado Libre\", \"no sé qué herramienta usar\", \"what should I use for this\", \"help me pick the right tool\". NOT for: a request that already names its workflow (load that skill); the map of tools, credits and files (use riftland); learning the Riftland app step by step (use guided-tour); a plain image or video request (use create)."
version: 1.0.0
---

# Route a plain request

The user says what they want in their own words; you pick the Riftland skill that does it, ask at most one question, and start. Most people do not know the names of the studios and should never need to.

## How to route
1. Read the request and the context you already have (a link, a photo, an open page, the conversation). Find the row below whose phrasing is closest.
2. Ask the row's question only if the request and the context do not answer it. One question, with the recommended option first. Otherwise ask nothing and say your defaults in one line.
3. Load the target skill (`skill_get` with its `skill_id`, or the installed `riftland-<id>`) and follow it. A plain image or video with no workflow goes to `plan`, then `create` with the `max_credits` the user agreed to (skill `create`).
4. Unsure between two rows: pick the cheaper path and say what the other one would add.

## Intent table
| They say | Skill | The one question (only if unknown) | Default |
|---|---|---|---|
| «un video para vender esto», «un reel de este producto» | `ecommerce-product-video` | «¿Lo presenta una persona o se luce el producto solo?» | 9:16, 15 s |
| «una foto linda del producto» | `product-photoshoot` | «¿Para dónde es: tienda, redes o un anuncio?» | 4:5 for social, 1:1 for a store |
| «foto con fondo blanco» (a photo they have) | `photo-retouch` | — | 1:1, same photo on white |
| «foto con fondo blanco» (for a listing) / «para Mercado Libre» | `marketplace-cards` | «¿Solo la principal o el set completo?» | 1:1, main image |
| «fotos de producto en lote», «packshots» | `product-shots` | — | 4:5 |
| «que hable una persona» (with a product) | `ugc-video-ad` | «¿Qué tiene que decir de tu producto?» | 9:16, 15 s |
| «que hable una persona» (a message, no product) / «un avatar que presente mi servicio» | `talking-avatar` | «¿Usamos tu cara o un presentador inventado?» | 9:16, 20–30 s |
| «un presentador inventado que siempre sea el mismo» | `ai-influencer` | — | — |
| «para historias», «para reels», «para TikTok» | the skill of the piece, in 9:16 | — | 9:16 |
| «5 anuncios para Meta», «una campaña» | `static-ads-campaign` | «¿Cuál es la web de tu marca?» | 4:5 and 9:16 |
| «hacé este anuncio con otro gancho» | `ad-remix` | — | — |
| «hacé este video viral con mi producto» | `viral-remake` | — | 9:16 |
| «sacale el fondo» (photo) | `photo-retouch` | — | transparent PNG |
| «sacale el fondo» (video) | `video-cleanup` | — | — |
| «mejorá esta foto» | `photo-retouch` or `relight-and-angles` | «¿Qué no te gusta: la luz, la nitidez o algo que sobra?» | — |
| «un logo en vector», «pasalo a SVG» | `logo-to-svg` | — | SVG |
| «una imagen para el Instagram de mi negocio», «un post» | `social-post` | — | 4:5 |
| «un carrusel», «una serie de imágenes» | `social-carousel` | «¿Cuántas imágenes?» | 5 × 4:5 |
| «un video de cine», «un cortometraje» | `storyboard-film` (quick, 4–6 shots) or `cinema-film` (dialogue, voices, a full cut) | «¿Tiene diálogos?» | 16:9 |
| «un plano de película» | `cinematic-shot` | — | 16:9, 8 s |
| «música», «voz en off», «un locutor» | `voiceover-and-music` | «¿Para qué video es?» | — |
| «un video explicativo sin cara» | `explainer-video` | — | 9:16 |
| «un video de mi app» | `app-promo-video` | — | 9:16 |
| «una miniatura de YouTube» | `youtube-thumbnail` | — | 16:9 |
| «usá las fotos de esta página» | `page-to-creative` | — | — |
| «la marca de mi web», «mis colores» | `brand-kit` | — | — |
| «ahora en vertical», «otra versión», «mejor calidad» (after a result) | `result-followups` | — | — |
| «¿cuánto cuesta?», «¿cuántos créditos tengo?» | `credits-coach` | — | — |
| «no sé nada de esto», «es mi primera vez» | `beginner-mode` (and keep routing) | — | — |
| «¿cómo hago X en Riftland?» | `guided-tour` with the Copilot inside riftland.io; elsewhere, `guide` or the umbrella skill `riftland` | — | — |
| anything else that is one image or one video | `create` | what `plan` asks | what `plan` picks |

The full list with one line per skill: `skills_list`. Check the balance with `account_overview` only when the path is expensive (video, campaigns, films) or the user asks.

## Format words
- «para historias», «para reels», «para TikTok», «vertical» → 9:16.
- «para el feed», «para Instagram» (an image) → 4:5; «cuadrado» → 1:1.
- «para YouTube», «para la web», «horizontal» → 16:9. Video has no 4:5: a feed video is 1:1.

## Tone
Rioplatense Spanish with «vos» when the user writes in Spanish. Short, calm sentences, no exclamation marks, no «mágico» or «increíble». Name what they will get («un video vertical de 15 segundos»), not the studio, unless they ask.

## Mistakes to avoid
- Asking about format, duration and style one after another: one question, the rest are defaults.
- Sending a product video to `create` when the user has a product page: the product studios read the page and keep the product faithful.
- Naming models or studios to someone who did not ask.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- Call `page_context` first when the request says «esto», «este producto» or «esta página»: its `kind` often settles the row (a product page → `ecommerce-product-video` or `product-photoshoot`; an `instagram_profile` → `social-post`; a page of riftland.io → `guided-tour`).
- Ask the one question with `ask_user`, the recommended option first.
- A Riftland tool you need is not loaded: find it with `tool_search_tool_bm25`.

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
