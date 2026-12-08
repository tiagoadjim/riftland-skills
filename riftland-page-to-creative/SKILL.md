---
name: riftland-page-to-creative
description: "Use a web page (a product page, a store, a brand site, a profile) as raw material for any creative: read the product and the brand, pick the right photos, mine the reviews for hooks, and check the rights before using anything. Use when: \"usá esta página\", \"con las fotos de esta publicación\", \"leé las reseñas y armá algo\", \"make something from this page\", \"use this product listing\". NOT for: setting up the brand kit itself (use brand-kit); a promo video of the product on the page (use ecommerce-product-video); a listing image set for a marketplace (use marketplace-cards); remaking a video from a social post (use viral-remake)."
version: 1.0.0
---

# From a page to a creative

The page the user points at (their product page, their store, their brand site, a listing, a profile) holds what a good piece needs: the real product, its photos, its price, the brand's look and what customers say. Read it before asking anything, then hand it to the skill that makes the piece.

## Get the page
- A link: `products_add` with `url` reads a product or service page (name, price, description, images) and returns a product you can reuse by id. `brand_create` with the site `url` reads the brand (logo, palette, type, tone, products); check `brands_list` first so you do not create it twice.
- Photos from the page: pass public image URLs as they are, or import them with `media_import_url` to reuse them by id. Look at them with `media_view` before choosing.
- A page Riftland cannot read (blocked, behind a login, a social profile): ask the user to paste the text and upload two or three photos (`media_upload`).
- Reviews: ask the user to paste a few if the page reader did not bring them.

## Pick the images
- Prefer the product alone, sharp, on a clean background, largest size. Then one photo in use. Skip banners with text, collages, thumbnails and images with someone else's watermark.
- Two or three references are enough; more often confuse the result.
- If the photos are poor (small, dark, cluttered), say so and suggest one clean photo of the real product: the result can only be as faithful as the photo.

## Read the reviews for hooks
- Look for what repeats: a benefit people mention unprompted, an objection that turned out wrong («pensé que era chico, pero…»), the moment they use it.
- Turn it into a hook in the customer's language: «La mochila que entra en el avión y aguanta la lluvia». Never copy a review word for word with a name, never invent a quote, a rating or a number of sales.
- Claims about health, results or prices must come from the page or the user, written exactly.

## Respect rights
- If the page is not the user's own (another seller, a competitor, a news site), say in one line that they should only use photos and texts they have the right to use, and offer to make new images of their own product instead.
- People in the page's photos: never turn them into a character or a presenter without their permission. A real person in references needs the user's yes on consent (the studio skills say how).
- Logos and brands that are not the user's: do not put them in the piece.

## Hand it to the right skill
| The user wants | Skill |
|---|---|
| A promo video of this product | `ecommerce-product-video` |
| Product photos (catalog, in use, banner) | `product-photoshoot` |
| A listing set for a marketplace | `marketplace-cards` |
| A post for their social media | `social-post` |
| Ads with headline and call to action | `static-ads-campaign` |
| A plain image or video | `plan`, then `create` with the agreed `max_credits` (skill `create`) |

Pass what you read: the product id or its photos as references, the hook you found, the brand id. Say in one line what you took from the page («Tomé la foto principal, el precio y lo que más repiten las reseñas: que no se arruga»).

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- `page_context` tells you the kind of page and the user's text selection; `extract_product` gives name, price, variants and every image at full size (check `confidence`); `extract_brand` gives logo, palette, fonts and a tone sample to pass to `brand_create`.
- `get_page_text` brings the reviews and the description; `collect_images` lists the page's images with their size and alt text.
- When it is unclear which photo or product they mean, `pick_element` lets them point at it.
- `import_to_riftland` brings the chosen images into their library (it also handles images that need the page's session) and returns ids to pass to any Riftland tool.
- A page of another seller: say the rights line before importing anything.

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
