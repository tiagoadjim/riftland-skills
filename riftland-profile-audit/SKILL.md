---
name: riftland-profile-audit
description: "Audit a social profile (the user's own or a competitor's): what a new visitor understands in three seconds, bio and link, visual consistency, content mix and formats, what the best posts have in common, the gaps, and the three pieces worth making next, ready to produce. Use when: \"mirá mi Instagram y decime qué mejorar\", \"¿por qué no crece mi cuenta?\", \"analizá el perfil de mi competencia\", \"audit my profile\", \"what is this account doing well\". NOT for: the brand's look and voice from a website (use brand-read); general advice with no profile to look at (use social-playbook); a full month plan (use content-calendar)."
version: 1.0.0
---

# Audit a social profile

An honest, specific look at one profile, ending in work that can be made today. An audit that could be pasted under any account is worthless: every finding names a post, a line of the bio or a number that is on the page.

## What you need
The profile itself: its name, bio, link, counts and the last nine to twenty posts, with their captions and, where visible, likes, comments or views. If you cannot open it, ask the user for three screenshots: the top of the profile, the grid, and their best post. Public images can be brought in with `media_import_url` and looked at with `media_view`.

## Read it in this order
1. Three seconds: from the name, the photo and the bio alone, what does this account sell, to whom, and where? If a stranger cannot tell, that is finding number one.
2. Bio and link: a clear promise, a place or a reach («envíos a todo el país»), one call to action, a link that goes where the action happens. Highlights with covers that match.
3. The grid as a whole: do the last nine posts look like one brand? Colors, type on images, photo style, how much text. Consistent does not mean identical.
4. Content mix: count formats (photo, carousel, video) and pillars (product, tips, behind the scenes, proof, direct sale). All product, or no product at all, are both a problem. Skill `social-playbook` has the healthy mix.
5. What works: compare the visible counts across posts. What do the top three share (a face, a before and after, a price, a question)? What do the bottom three share?
6. Hooks and captions: do the first lines stop a scroll? Is there a call to action? A voice?
7. Rhythm: dates of the last posts. Regular, in bursts, or abandoned.

## Be careful with numbers
- Use only the counts you can see. Never estimate reach, engagement rate or growth you cannot compute from the page.
- A comparison inside the profile («tus videos tienen el triple de comentarios que tus fotos») is solid; a comparison with «the average» is not.
- A competitor's profile: describe what they do and what can be learned. Never copy a piece, a photo or a caption.

## The report
Short enough to read on a phone:
- One sentence on what the profile communicates today.
- Three things that work, each with its example.
- Three things to fix, in order of impact, each with the fix («La bio no dice dónde están: sumá "Palermo · envíos a CABA"»).
- Three pieces to make next: format, hook, what it shows, and why it should work for this account.
End by offering to make the first one now.

## Make the next pieces
Read the brand first (`brands_list`; skill `brand-read` when it is not saved). Each piece: `plan` with the idea, the format and the brand's look, the price shown, then `create` with the agreed `max_credits`. Write the caption and the hashtags for each (skill `social-post`).

## Mistakes to avoid
- A list of ten generic tips. Three findings with evidence beat ten without.
- Judging by taste. Say what the audience answered to.
- Prescribing daily posting to someone who posts once a month: propose a rhythm they can keep.
- Promising growth.

## With the Riftland Copilot browser tools
These tools exist only in the Riftland Copilot (the Chrome side panel). In any other client, skip this section: the steps above already work.
- `page_context` confirms the page is a profile; `extract_social` returns handle, name, bio, link, counts and the posts on screen with caption, kind and visible counts.
- Photograph the top of the profile and the grid: consistency is judged by eye, not from text.
- Scroll to load more posts and call `extract_social` again; twelve to twenty posts are enough.
- Open the two or three best posts (a click on each) when the grid does not show captions or counts, read them and go back.
- The link in the bio opens in a new tab: check that it goes where the bio promises.
- Close with the three pieces as choices in `ask_user`; the one they pick goes to `request_approval` and then to `show_results`.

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
