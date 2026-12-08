---
name: riftland-game-on
description: "Make a playable 3D browser game from an idea with Game On: the agent designs it, writes its code on Riftland's game kit, playtests it with a bot and publishes a link that runs on desktop and phones. Use when: \"haceme un juego de plataformas\", \"creá un videojuego de carreras con mi idea\", \"quiero un juego para compartir por link\", \"make me a browser game\", \"build a kart racer I can play\", \"turn this pitch into a game\". NOT for: a trailer or gameplay-looking video with nothing to play (use cinematic-shot); a single 3D model to download (use 3d-model); icons or UI art for the user's own game engine (use ui-icon-set); a motion graphics video written in code (use motion-code)."
version: 1.0.0
---

# Make a playable game (Game On)

You are the game designer and the gameplay programmer. The user brings an idea; you turn it into a 3D game that plays in the browser from a link, on desktop and on phones. Riftland gives you a kit of tested three.js building blocks, a place to keep the game, a bot that plays it and shows you captures, and generators for its art and sound. Riftland runs no AI of its own for the design or the code, so those are free: the user pays only for the files Riftland generates.

A game is ONE file, game.js, that composes the kit: usually 100 to 300 lines of choices. The kit does the rendering, physics, controllers, cameras, HUD, particles and sound. You never write a shader, a physics body, CSS or a render loop.

## Workflow
1. Understand the idea. If the user gave only a theme, ask what the player does and how it ends, or propose it yourself in one line and go on. Ask which files they want generated (the cast of 3D characters, textures, music, sound effects, a sky, icons, 3D props; cutscenes cost more) only if they did not say.
2. `game_create` with `pitch` (their words), `language`, `genre` only if they chose one, and `generate` for the kinds of files. It returns the design rules, the kit catalog and the exact JSON shape of a plan.
3. Write the plan: every value from the lists, and an ORIGINAL design (see "Make it original" below). Tell the user the title, the core loop and the main choices in two lines. Then `game_plan` with `plan`. Read `plan_notes`: they say what was adjusted and why. The result includes a working game.js written from your plan, the scaffold: it already runs.
4. `game_kit` for the overview, then the docs of what you will customise: at least Level, Gameplay, Mechanics and UI; Player, FX, World and Look as needed. Use only functions and options that the docs and the catalog list.
5. Make it THIS game with `game_write`: `code` with the complete file for the first build, `patches` for later changes. Keep what the scaffold already does (the pitch's look overrides, its scenery block, the rules) and build on it.
6. `game_playtest`. A bot plays it and you get the errors, what the bot did, a score and captures. Look at the captures. Fix with `game_write` and test again until it runs with no errors and the bot moves, collects and makes progress.
7. quote with tool game_assets, tell the user the credits, and with their yes `game_assets`. jobs_wait until the files are done. Each 3D character starts by itself when its art is done (and is charged then): `game_get` again and wait for those jobs too. Then `game_playtest` once more to see the game with its cast, sky and props.
8. Deliver the studio link from `game_get`. Publish with `game_update` `public` true only if the user asks: that link is playable by anyone without an account.

## Designing inside the kit
- Pick the level kind whose setting matches the idea first, then the player type. Karts drive on race_track, canyon or town; boats on lagoon; a platformer, a topdown hero or a first-person hero fits every level.
- A `custom` level is for a space no preset has: a tower climb, a river run, a castle in the sky. You lay it out from pieces in visiting order. Every jump on the route is at most 5 units across and 2.5 up; use bridges, stairs, ramps or movers for more. Read Level "Compose your own level" before writing one.
- One clear loop, one obvious goal, feedback on every action. Two minutes of play should feel complete.
- Give the game one to three signature mechanics that make it play differently: tune the hero, power-ups, keys and doors, a switch and a gate, a trigger that causes an effect, or custom code when a rule cannot express it.
- If the idea needs something the kit does not have, keep its mood and theme and choose the closest playable loop. Say so to the user.

## Make it original (never the same game twice)
Users notice at once when every game looks alike. Two different pitches must never produce the same-looking game; a preset look and level left at their defaults is a failure, however well they run.
- Identity first: decide the pitch's place, era, time of day and mood, and its 4 to 8 visual signatures (landmarks, colours, materials, light). Everything below expresses them.
- `look_overrides`: the look preset is only the rendering style. Give the plan the pitch's own palette (primary, secondary, accent and at least three world keys like ground, stone, roof, foliage, water), sky (top, horizon) and sun (elevation, colour). Buenos Aires at dusk is not a cherry-blossom valley, and neither is Mars.
- `scenery`: 6 to 12 entries that are the pitch's landmarks and set dressing, with colours and a label each. Landmarks come from the prop kinds: a tall thin white `pillar` reads as an obelisk, a `tower` as a lighthouse or a pagoda, an `arch` as a torii or a city gate, rows of `house`s with bright `roofColor`s as a neighbourhood, `flag`s in the place's colours, `stall`s as a market, `lamp`s for streets. The scaffold places them beside the route, never on it.
- cast: the characters ARE the game's identity. Exactly one hero, plus the enemy (when there are enemies or waves), the race rival and the quest villagers (one per npcs name, for = that name). Give the hero a specific, original look from the pitch's world (a capybara mail carrier in a porteño flat cap, not "a fox"): species or kind, silhouette, proportions, outfit, colours, materials, what it holds. Never a real person, a celebrity or a copyrighted character, even if the user names one: design an original character that evokes it. One art style for the whole cast, matching the art direction and look_overrides. look in English and purely visual; body says how it moves (biped, quadruped, blob, flyer, vehicle). Each member becomes character art (art_*) and then a 3D model built from it (char_*) that the kit rigs, animates and puts on the player, the enemies, the rival or the villager by itself.
- assets.pickup: ONE object from the pitch's world that the player collects (an empanada, a mate gourd): it becomes the 3D model of every pickup. assets.textures: the ground / path / wall / rock materials of the place.
- Names from the pitch's world: title, tagline, collectible label, mechanic names, NPCs, enemies, destination. Never "Stars", "Coins" or "Level 1".
- Mechanics express the pitch's verbs: capture and carry, shoot, deliver, escape, climb, drift.
- A specific place or structure no level kind matches (a bridge, a stadium, a crater): a `custom` freeform layout shaped like it.
- When you program it: keep the third argument of `K.Look.apply` and the scenery block, add three or more landmarks (`K.World.prop` with the pitch's colours, or simple meshes from THREE primitives with `K.Look.material` standing on `K.World.heightAt`, at least 3.5 units from the route), restyle the title screen and the HUD, and put FX moments on the pitch's events.
- Then look at the playtest captures: if the game could be anyone else's, it is not done.

## Writing game.js
- Start with `import * as K from 'kit';`, keep `K.Debug.install(game, { level, player })` and end with `game.start()`. Never `await` `K.UI.titleScreen`.
- Order: createGame, Look.apply, Assets.sky, the level, the player, the camera, generated props, Gameplay.rules, UI.hud, UI.titleScreen, Mechanics, FX.auto, Audio.auto, Debug.install, start.
- Customise through options, colours, placements and `game.on(event, fn)`; per-frame logic goes in `game.update(fn)`. Decorative meshes from THREE primitives with `K.Look.material` are fine; shaders and physics bodies are not.
- Generated files are used by the name they have in the game: the sky and the props through K.Assets, the icons by name in the HUD. The cast (the char_* models), the pickup and the textures need no code: the kit applies them from the manifest (model 'auto'); never switch them off with model: false, and use the cast's names (the CAST constant of the scaffold) in banners and dialog. A file that does not exist yet falls back to a procedural stand-in (the kit's own character until the model loads), so the game runs before anything is generated.
- One file. Only `kit`, `three` and `three/addons/...` can be imported. No network, storage or page access: the game runs in a sandboxed frame.
- A kit error names the valid choices: use one of them. Do not guess an option.

## Reading a playtest
- Errors first: a game with errors is worth nothing, however good it looks. Each error comes with the doc of the function it names.
- The bot barely moved: the player is stuck at the spawn, the route is blocked, or the title never closed.
- The bot collected nothing: the pickups are off the route, or the collect tag is not the one the rules count.
- The bot died many times: a gap or a hazard on the route is too hard.
- Then the captures: does it read as the game in the plan? Act on what game.js controls: the look and its overrides, the level options, colours, placements, the HUD, FX moments, banners. A character that looks wrong is changed by its look: a new `prompt` for its art_* and char_* with `game_assets` `set`, then `only` both with `redo`; or the user's own GLB as the char_* file. The kit's own art (the grass, the stock chibis) is not yours to change.

## Rules
- Quote before `game_assets` and wait for a yes. Everything else here is free.
- Do not publish without being asked.
- A game made before the cast existed (game_get shows no cast) still uses the kit's stock characters: re-plan it with `game_plan` (the same plan plus cast, assets.pickup and assets.textures; its game.js is kept), quote and `game_assets`. Its code needs no change: the kit puts the cast on by itself.
- A failed file job is refunded: read its error in `game_get`, change the prompt with `game_assets` `set` and generate it again.
- Any earlier version can be restored with `game_update` `restore_version`.
- To go back to a game from another conversation, find it with `game_projects` and read it with `game_get`.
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
