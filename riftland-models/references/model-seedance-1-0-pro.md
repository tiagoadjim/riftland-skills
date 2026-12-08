<!-- generated from Riftland's knowledge base: model "seedance-1.0-pro", version 6d9b47adcb8a, checksum 3ed0a0d4. Do not edit. -->

# Seedance 1.0 Pro

The earlier Seedance: silent clips with smooth motion and steady frames, from text or a first and last frame.

## Use it for

- Silent b-roll and product shots in volume
- Animating a still image, with an exact last frame when needed
- Clips that get their sound or music added afterwards
- Short loops and design previews

## Pick something else when

- Speech, sound effects or music in the clip: pick a model with native sound.
- Reference images, videos or audio: pick a model that takes references.
- Long takes of complex action: pick a model built for long takes.

## Strengths

- Smooth motion with strong temporal consistency, from text prompts and image first frames. [V]
- Suited to multi-shot storytelling, ads and design previews. [V]

## Watch out for

- Renders no sound and takes no reference inputs. [R]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** Subject, action, scene, lighting and colour, camera, style, quality, then constraints.
- **Length:** Medium: a sentence or two for each part of the order that matters, and nothing more.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Write constraints as plain sentences at the end of the prompt: keep it subtitle-free, do not generate a watermark.
- **Camera:** One camera move per shot, written first inside the shot. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **Several shots:** Label shots Shot 1, Shot 2, Shot 3. Inside each shot: camera move, then action, then position. Avoid precise timestamps on this version: they are unstable.
- **From a start frame:** Describe the motion, not the picture: the start image is the anchor. Say what moves and how the camera behaves.

Tips:
- Prefer slow, gentle motion: walking, turning, pouring.
- One camera move per shot, one clear action per shot.
- Write constraints as plain text at the end.
- Lighting and time of day belong with the scene, before the camera.

Avoid:
- Sprinting, big jumps and violent rolls: the vendor advises slow, gentle motion.
- Speech and sound cues: this model renders a silent clip.
- Precise second-by-second timing blocks on this version.

## Examples

**Ask:** A cup of tea being poured, calm and warm.

```text
Close-up of tea being poured into a white cup on a wooden table, the camera holds still, warm morning light from a window, steam rising slowly. Calm, natural colours. Do not generate a watermark.
```

**Ask:** A product turning on a pedestal.

```text
A white sneaker turns slowly on a stone pedestal, the camera pushes in gently, soft studio light moving across its surface, dust floating in the air. Clean background. Keep it subtitle-free.
```

## Facts

- Durations: 2–12 s
- Resolutions: 480p, 1080p
- Aspect ratios: 1:1, 16:9, 9:16, 4:3, 3:4, 21:9
- Start frame: optional
- End frame: yes
- Reference inputs: none
- Extend a clip: no
- Edit a clip by prompt: no
- 480p draft finished at 1080p: no
- Sound: none
- Camera move: not offered for this model (describe the move in the prompt)
- Repeatable with a seed: yes
- Director tags (provisional): i2v
- Recommended pick for: no mode today
- An end frame needs a start frame: without one the request is refused (nothing is charged).
- Renders no sound.

## In its family

The silent Seedance. Pick a newer sibling for sound, references or longer takes, and the fast sibling for quick tests.

Same family: Seedance 2.5, Seedance 2.5 Draft, Seedance 2.5 Flash, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 Mini, Seedance 1.0 Pro Fast.
