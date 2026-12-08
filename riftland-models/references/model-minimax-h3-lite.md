<!-- generated from Riftland's knowledge base: model "minimax-h3-lite", version 6d9b47adcb8a, checksum dd6a4d4b. Do not edit. -->

# MiniMax H3 Lite

The lightest member of the newest MiniMax family: sound-always clips with frames and references, built for drafts and variations.

## Use it for

- Concept previews and creative drafts with sound
- Many variations that explore a direction before the final render
- Animating a still image, or moving between a first and a last frame
- Trying a reference set before committing to a full-size take

## Pick something else when

- A final, detailed take: pick the full-size model of this family.
- A silent clip: its sound cannot be switched off, so pick a model with a sound switch or without sound.
- Strict camera control: pick a model that has native camera commands.

## Strengths

- Generates synchronised sound natively. [V]
- Built for quick iteration while keeping the family's frame and reference inputs. [V]

## Watch out for

- Sound is always generated and there is no switch, so ask for the sound you want or accept what the model adds. [R]
- A draft-grade model: expect less detail than its siblings. [V]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** No vendor guide was found, so use the shared technique: one clear action and one camera move per shot, lighting with the scene, quoted speech with a speaker, named sound sources.
- **Length:** Short to medium: one scene and one action.
- **Exact words:** Put words that must appear in quotes and say where they sit in the frame.
- **References:** Name each reference input by its tag, in the order you attached them (@Image1, @Video1, @Audio1), and say what each one is for.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Describe what you want, and keep any exclusion to one short plain sentence.
- **Camera:** One camera move per shot, in plain film terms: push in, pan, orbit. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **Sound and dialogue:** Sound is always on and cannot be switched off, so describe the sound you want: speech in quotes with who says it, and each sound source by name. Add an ambience line.
- **From a start frame:** Describe the motion, not the picture: the start image is the anchor. Say what moves and how the camera behaves.

Tips:
- Write the prompt you would write for the final take, so the draft that wins carries over.
- Always describe the sound: it is generated either way.
- Change one thing at a time between variations.

Avoid:
- Leaving the sound unspecified: the model will add its own.
- Judging fine detail on a draft: render the chosen take on a fuller sibling.

## Examples

**Ask:** A chef plating a dish, with the kitchen sounds.

```text
Close-up of a chef placing a slice of lemon on a plated fish dish in a busy restaurant kitchen, steam rising, shallow depth of field, warm light. One slow push in. Sound: sizzling pans, clinking plates, a muffled voice calling "Order up."
```

Riftland wrote this example from general video technique applied to this model (no vendor guide was found, so it is not a form the maker published). One action, one camera move, named sound sources and quoted speech.

**Ask:** A product shot of a perfume bottle with the brand name.

```text
A glass perfume bottle on a dark mirror surface, the brand name "AURELIA" in thin gold capitals on the label, the camera slowly circles it, soft highlights moving along the glass. Sound: a low, soft shimmer.
```

Riftland wrote this example from general video technique applied to this model (no vendor guide was found, so it is not a form the maker published). The brand name is in quotes and its place is stated.

## Facts

- Durations: 4–15 s
- Resolutions: 480p, 720p
- Aspect ratios: 1:1, 16:9, 9:16, 4:3, 3:4, 21:9
- Start frame: optional
- End frame: yes
- Reference inputs: up to 9 images, 3 videos, 3 audio files (named @Image1, @Video1, @Audio1 in the prompt; not with a start or end frame)
- Extend a clip: no
- Edit a clip by prompt: no
- 480p draft finished at 1080p: no
- Sound: always on (it cannot be switched off)
- Camera move: not offered for this model (describe the move in the prompt)
- Repeatable with a seed: yes
- Director tags (provisional): i2v
- Recommended pick for: no mode today
- Sound is always on: there is no switch.
- An end frame needs a start frame: without one the request is refused (nothing is charged).
- Renders 720p as 768p; 480p is the cheaper tier.
- A reference audio needs at least one reference image or video with it: audio alone is refused (nothing is charged).

## In its family

The draft sound-always MiniMax. Pick the faster sibling for everyday clips, and the full-size sibling for the final take.

Same family: MiniMax H3, MiniMax H3 Highspeed, Hailuo 2.3.
