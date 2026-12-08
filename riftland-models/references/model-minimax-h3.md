<!-- generated from Riftland's knowledge base: model "minimax-h3", version 6d9b47adcb8a, checksum 4f080e2c. Do not edit. -->

# MiniMax H3

MiniMax's newest video model: native stereo sound that is always on, and text and brand rendering.

## Use it for

- Clips with their own sound track, such as ambience and speech
- Product and brand clips with a name or label in view
- Animating a still image
- Short story beats with a clear action

## Pick something else when

- A silent clip: its sound cannot be switched off, so pick a model with a sound switch or without sound.
- Strict camera control: pick a model that has native camera commands.

## Strengths

- Generates synchronised stereo sound natively. [V]
- The maker reports accurate text and brand rendering. [V]

## Watch out for

- Sound is always generated and there is no switch, so ask for the sound you want or accept what the model adds. [R]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** No vendor guide was found, so use the shared technique: one clear action and one camera move per shot, lighting with the scene, quoted speech with a speaker, named sound sources.
- **Length:** Short to medium: one scene and one action.
- **Exact words:** Put words that must appear in quotes and say where they sit in the frame.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Describe what you want, and keep any exclusion to one short plain sentence.
- **Camera:** One camera move per shot, in plain film terms: push in, pan, orbit. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **Sound and dialogue:** Sound is always on and cannot be switched off, so describe the sound you want: speech in quotes with who says it, and each sound source by name. Add an ambience line.
- **From a start frame:** Describe the motion, not the picture: the start image is the anchor. Say what moves and how the camera behaves.

Tips:
- One clear action and one camera move per shot.
- Always describe the sound: it is generated either way.
- Keep a character recognisable with two or three fixed features and one consistent label.

Avoid:
- Leaving the sound unspecified: the model will add its own.
- Several actions or camera moves in one shot.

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
- Resolutions: 720p, 1080p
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
- Renders 720p as 768p and 1080p as 1440p.
- A reference audio needs at least one reference image or video with it: audio alone is refused (nothing is charged).

## In its family

The sound-always MiniMax. Pick the other MiniMax model for character motion and expressions with native camera commands, and a model with a sound switch when you may want silence.

Same family: MiniMax H3 Highspeed, MiniMax H3 Lite, Hailuo 2.3.
