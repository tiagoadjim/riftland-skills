<!-- generated from Riftland's knowledge base: model "seedance-1.0-pro-fast", version 6d9b47adcb8a, checksum 8b1c34aa. Do not edit. -->

# Seedance 1.0 Pro Fast

The quickest Seedance: silent clips from text or a first frame, for rapid iteration.

## Use it for

- Quick tests of a prompt, a framing or a camera move
- Many silent variations of one idea
- Animating a still image
- Drafts that will be redone on a larger model

## Pick something else when

- Speech, sound effects or music in the clip: pick a model with native sound.
- An exact last frame or reference inputs: pick a model that takes them.
- The final version of an important clip: pick a larger model.

## Strengths

- An accelerated pipeline that keeps smooth, cinematic motion and strong temporal consistency. [V]
- Made for rapid iteration in creative tools and production workflows. [V]

## Watch out for

- Renders no sound, takes a first frame only and no reference inputs. [R]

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
- Resolutions: 480p, 720p, 1080p
- Aspect ratios: 1:1, 16:9, 9:16, 4:3, 3:4, 21:9
- Start frame: optional
- End frame: no
- Reference inputs: none
- Extend a clip: no
- Edit a clip by prompt: no
- 480p draft finished at 1080p: no
- Sound: none
- Camera move: not offered for this model (describe the move in the prompt)
- Repeatable with a seed: yes
- Director tags (provisional): i2v
- Recommended pick for: no mode today
- Renders no sound.

## In its family

The rehearsal Seedance: try the idea here, then render it on the standard silent sibling or a newer sibling with sound.

Same family: Seedance 2.5, Seedance 2.5 Draft, Seedance 2.5 Flash, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 Mini, Seedance 1.0 Pro.
