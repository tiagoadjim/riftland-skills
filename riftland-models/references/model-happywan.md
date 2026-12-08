<!-- generated from Riftland's knowledge base: model "happywan", version 6d9b47adcb8a, checksum 08dc22ec. Do not edit. -->

# HappyWan

Alibaba's all-in-one video model: long takes in one pass with native sound, frames and a large reference set.

## Use it for

- Long takes in one pass
- Ad films and short series where characters and products must stay the same
- A large set of reference images, videos and audio clips
- Dialogue and on-screen text in many languages

## Pick something else when

- Repeating an exact take: it takes no seed.
- A quick draft: pick a faster model, or the Prime sibling.

## Strengths

- Generates long clips in a single pass, with native audio. [V]
- Takes a large set of reference images, videos and audio clips to keep characters and products consistent. [V]

## Watch out for

- Takes no seed, so a render cannot be repeated exactly. [R]
- May add dialogue you did not ask for unless the prompt says No dialogue. [V]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** An overall description, then Shot blocks with time ranges, then dialogue, then sound effects and music, then the style.
- **Length:** Medium: one overall paragraph, then a few lines per shot.
- **References:** Name each reference input by its tag, in the order you attached them (@Image1, @Video1, @Audio1), and say what each one is for: a face, a product, an outfit, a voice.
- **Leaving things out:** Treat exclusions as prompt text: write them as plain sentences. Riftland sends no separate exclusion field for this model.
- **Camera:** Describe the camera inside each shot. Write One continuous take when you want no cuts. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **Several shots:** Write the overall description, then Shot 1 [start-end], Shot 2 [start-end] and so on. Write One continuous take to avoid cuts.
- **Sound and dialogue:** Write speech as: Mia says: "Let's go." Then a sound-effects line and a music line. Write No dialogue when you want none, or the model may add some. Write Lip sync when it matters.
- **From a start frame:** Describe the motion, not the picture: the start image is the anchor. Say what moves and how the camera behaves.

Tips:
- Open with an overall description, then the shot blocks.
- Say No dialogue when the clip should have none.
- Write Lip sync when a face speaks to the camera.
- Put sound effects and background music on their own lines.

Avoid:
- Leaving dialogue unspecified: the model may add some.
- Cuts you did not plan: write One continuous take.

## Examples

**Ask:** A boy alone in a playground, then a friend arrives.

```text
Overall description: a quiet playground in late afternoon, soft golden light. Shot 1 [start-end]: a boy sits alone on a low wall in the corner, kicking his feet, the camera holds still. Shot 2 [start-end]: another child runs in from the left and sits down beside him, the camera pushes in a little. Sound effects: distant traffic, a swing creaking. No dialogue.
```

**Ask:** A fox walking through snow.

```text
A red fox walks through deep snow between bare birch trees at dawn, breath visible in the cold air, the camera tracks it from the side. One continuous take.
```

## Facts

- Durations: 2–45 s
- Resolutions: 480p, 720p, 1080p
- Aspect ratios: 16:9, 9:16, 1:1, 4:3, 3:4, 21:9
- Start frame: optional
- End frame: yes
- Reference inputs: up to 50 images, 10 videos, 10 audio files (named @Image1, @Video1, @Audio1 in the prompt; not with a start or end frame)
- Extend a clip: yes (the duration is the seconds to add; the result is the clip followed by the new seconds)
- Edit a clip by prompt: yes (`edit_video`: the result is the same clip, about as long, with what the prompt asks changed; its seconds are charged too)
- 480p draft finished at 1080p: no
- Sound: optional (it can be switched off)
- Camera move: not offered for this model (describe the move in the prompt)
- Repeatable with a seed: no
- Director tags (provisional): audio, i2v
- Recommended pick for: no mode today
- An end frame needs a start frame: without one the request is refused (nothing is charged).
- Takes no seed: every render is a new take.
- Up to 45 s in one pass.
- Can extend a clip and edit an existing clip by prompt (the edit keeps the clip's length).

## In its family

The long-take Wan with the largest reference set. Pick the Prime sibling for the same options rendered faster.

Same family: Wan 2.6, Wan 3.0 Prime, HappyWan Prime.
