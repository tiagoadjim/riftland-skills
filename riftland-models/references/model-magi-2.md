<!-- generated from Riftland's knowledge base: model "magi-2", version 6d9b47adcb8a, checksum 49a236a4. Do not edit. -->

# MAGI-2

Sand AI's flagship video model: long, high-resolution clips with synchronised sound, including dialogue with lip-sync, in one pass.

## Use it for

- Dialogue scenes with lip-sync
- Long single takes
- Video with sound for series, variants and longer edits
- Clips with their own sound track: effects, ambience and music
- Animating a still image, with an optional last frame
- Keeping a subject consistent from reference images, videos or audio

## Pick something else when

- Quick low-resolution tests: it has a single high-resolution tier, so pick a model with a draft or a lower tier.
- Strict camera control: pick a model that has native camera commands.

## Strengths

- Generates synchronised sound in the same pass, including dialogue with lip-sync. [V]
- Keeps subjects and sound consistent from reference images, videos and audio clips. [V]
- Suits dialogue scenes, narrative shots and reference-driven work. [V]

## Watch out for

- It has one resolution tier, so a test clip renders at the same resolution as the final one. [R]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** No vendor guide was found, so use the shared technique: the subject and the action, the scene and the light, one camera move, then quoted speech with a speaker and named sound sources.
- **Length:** Short to medium for one shot; a long take can carry a few beats in order.
- **Exact words:** Put words that must appear in quotes and say where they sit in the frame.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Describe what you want, and keep any exclusion to one short plain sentence.
- **Camera:** One camera move per shot, in plain film terms: push in, pan, orbit. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **Sound and dialogue:** Put speech in quotes with who says it: Anna says: "Look at this." Name each sound source and add an ambience line. Turn sound off in Riftland for a silent clip.
- **From a start frame:** Describe the motion, not the picture: the start image is the anchor. Say what moves and how the camera behaves.

Tips:
- Say who speaks each quoted line, so the lip-sync lands on the right person.
- Describe the sound you want: speech, effects, ambience and music.
- Keep a character recognisable with two or three fixed features and one consistent label.

Avoid:
- A quoted line with no speaker: it may be spoken by anyone in frame, or not at all.
- Several actions or camera moves in one short shot.

## Examples

**Ask:** Two friends talking at a café table.

```text
Medium shot of two friends at a small café table by the window, afternoon light. The woman in the red coat leans in and says: "You won't believe who called me." The man laughs and puts his cup down. Sound: café chatter, a coffee machine hissing, soft jazz in the background.
```

Riftland wrote this example from general video technique applied to this model (no vendor guide was found, so it is not a form the maker published). Quoted speech with who says it, and each sound source by name.

**Ask:** A product clip of a watch, from a photo.

```text
The watch turns slowly on its stand as the camera pushes in, light sliding across the steel case and the glass. Sound: a quiet mechanical ticking and a low ambient tone.
```

Riftland wrote this example from general video technique applied to this model (no vendor guide was found, so it is not a form the maker published). With a start image, describe the motion and the sound, not the picture.

## Facts

- Durations: 4–30 s
- Resolutions: 1080p
- Aspect ratios: 1:1, 16:9, 9:16, 4:3, 3:4, 21:9
- Start frame: optional
- End frame: yes
- Reference inputs: up to 10 images, 5 videos, 5 audio files (named @Image1, @Video1, @Audio1 in the prompt; not with a start or end frame)
- Extend a clip: no
- Edit a clip by prompt: no
- 480p draft finished at 1080p: no
- Sound: optional (it can be switched off)
- Camera move: not offered for this model (describe the move in the prompt)
- Repeatable with a seed: yes
- Director tags (provisional): audio, i2v
- Recommended pick for: no mode today
- An end frame needs a start frame: without one the request is refused (nothing is charged).
- Renders at 1080p only.

## In its family

The only model of its family. Pick it for dialogue with lip-sync and long takes with sound; for a quick draft pick a model with a lower tier.
