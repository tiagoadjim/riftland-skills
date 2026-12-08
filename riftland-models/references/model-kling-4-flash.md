<!-- generated from Riftland's knowledge base: model "kling-4-flash", version 6d9b47adcb8a, checksum da4058ab. Do not edit. -->

# Kling 4.0 Flash

The light, quick model of the newest Kling generation: the same prompting as its full-size sibling, at a smaller output size.

## Use it for

- Social clips where a smaller output is enough (upscale the finished clip in one click)
- Previews and rehearsals of a longer production
- Animating a still image from a start frame
- Holding a subject or a style with reference images or videos

## Pick something else when

- Clips with dialogue or sound: pick a model that generates sound.
- A clip that must end on a given frame: pick a model that takes an end frame.
- The sharpest output in one pass: pick the full-size sibling.

## Strengths

- Combines several reference images and videos in one request to hold subjects, style and motion. [V]
- Built for quick iteration and previews inside the newest Kling generation. [V]

## Watch out for

- Riftland offers it as a silent model, so dialogue and sound design have to come from elsewhere. [R]
- Takes a start frame only: the last frame cannot be fixed. [R]
- An independent report found moderation strict on a sibling release, so the same caution is sensible here. [I]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** Subject and action first, then the framing, then how the camera moves. Keep to one move at a time. No guide was published for this light model: the advice is its full-size sibling's.
- **Length:** Medium. Give the clip a clear arc: a start, a development and an end.
- **References:** Name each reference input by its tag, in the order you attached them (@Image1, @Video1), and say what each one is for.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Say what you want and leave the rest out.
- **Camera:** Describe the framing and how the camera behaves over time, for example holding still when the subject pauses. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **From a start frame:** Treat the start image as the anchor: describe only the motion and the camera, not what the picture already shows.

Tips:
- Name the move in plain words: orbit, tracking, push in.
- Describe the pace: steady, slow, abrupt.
- Rehearse here, then render the chosen take on the full-size sibling when it needs more detail.

Avoid:
- Asking for dialogue or sound design: it is a silent model here.
- Stacking several camera moves in one sentence.

## Examples

**Ask:** A quick vertical clip of a skateboarder for social media.

```text
A skateboarder rolls down an empty concrete ramp at sunset and lands a clean kickflip, the camera tracks beside him at knee height, warm low light, steady pace.
```

**Ask:** Animate my product photo with a slow push in.

```text
The camera slowly pushes in on the bottle while soft reflections slide across the glass and a few droplets run down its side.
```

## Facts

- Durations: 3–20 s
- Resolutions: 720p
- Aspect ratios: 16:9, 9:16, 1:1, 21:9
- Start frame: optional
- End frame: no
- Reference inputs: up to 10 images, 5 videos (named @Image1, @Video1 in the prompt; not with a start or end frame)
- Extend a clip: no
- Edit a clip by prompt: no
- 480p draft finished at 1080p: no
- Sound: none
- Camera move: sent as prompt text (there is no separate camera control)
- Repeatable with a seed: no
- Director tags (provisional): i2v
- Recommended pick for: no mode today
- Renders at 720p only; to get 1080p, upscale the finished clip (one click).
- The camera move you pick is sent as prompt text: there is no separate camera control.

## In its family

The quick, light newest Kling without sound. Pick the full-size sibling for long, sharp takes with a fixed last frame, and the dialogue sibling when people speak.

Same family: Kling 3.0 Pro, Kling 4.0, Kling 2.6 Pro.
