<!-- generated from Riftland's knowledge base: model "seedance-2.5-flash", version 6d9b47adcb8a, checksum d3a3b38b. Do not edit. -->

# Seedance 2.5 Flash

The lighter Seedance 2.5: the same multimodal workflow and native sound in a smaller, quicker model.

## Use it for

- High-volume iteration and previews of a long take
- Social clips that don't need the sharpest output (upscale the finished clip in one click)
- Trying references, frames or an extension before a final render
- Clips with sound, speech and ambience

## Pick something else when

- The sharpest output in one pass: pick the standard model.
- Complex, fast physical action with interacting subjects: the maker lists it as still weak on this generation.

## Strengths

- A lighter variant of the newest Seedance that keeps its prompt, frame, reference and extend workflow. [V]
- Generates sound natively: speech, effects and ambience. [V]

## Watch out for

- Trades the top output sizes of the standard model for speed. [V]
- The maker lists the physical plausibility of complex motion and the stability of scenes with several interacting subjects as still needing work. [V]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** Subject, action, scene, lighting and colour, camera, style, quality, then constraints.
- **Length:** Medium: a sentence or two for each part of the order that matters, and nothing more.
- **References:** Name each reference input by its tag, in the order you attached them (@Image1, @Image2, @Video1, @Audio1), and say what each one is for.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Write constraints as plain sentences at the end of the prompt: keep it subtitle-free, do not generate a watermark.
- **Camera:** One camera move per shot, written first inside the shot. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **Several shots:** Write shot blocks with a time range in square brackets for each: Shot 1 [start-end], then the camera move, the action, the position and the audio. Keep one camera move per shot.
- **Sound and dialogue:** Put sound last inside each shot: the camera move, the action, the position, then the audio. Write speech in double quotes: the woman says "We should go."
- **From a start frame:** Describe the motion, not the picture: the start image is the anchor. Say what moves and how the camera behaves.

Tips:
- Use a time range for each shot to control the pacing of a long take.
- One camera move per shot, one clear action per shot.
- Write speech in double quotes and constraints as plain text.

Avoid:
- Several actions or several camera moves in one shot.
- Complex action between several subjects: expect some failures and try again.

## Examples

**Ask:** A man running down a rainy alley, in three shots.

```text
Shot 1: side shot of a narrow alley at night, the camera tracks slowly beside a man in a dark coat as he starts to run; wet cobbles, steam from a vent. Sound: rain and footsteps. Shot 2: low angle from behind, the camera stays still as he runs away from it past neon signs. Sound: a distant siren. Shot 3: close-up of his face as he slows and looks back, the camera pushes in slowly. Sound: his breathing. Keep it subtitle-free.
```

**Ask:** A cup of tea being poured, calm and warm.

```text
Close-up of tea being poured into a white cup on a wooden table, the camera holds still, warm morning light from a window, steam rising slowly. Sound: the soft pour and a quiet room. Calm, natural colours. Do not generate a watermark.
```

## Facts

- Durations: 4–30 s
- Resolutions: 480p, 720p
- Aspect ratios: 1:1, 16:9, 9:16, 4:3, 3:4, 21:9
- Start frame: optional
- End frame: yes
- Reference inputs: up to 10 images, 5 videos, 5 audio files (named @Image1, @Video1, @Audio1 in the prompt; not with a start or end frame)
- Extend a clip: yes (the duration is the seconds to add; the result is the clip followed by the new seconds)
- Edit a clip by prompt: no
- 480p draft finished at 1080p: no
- Real people: a reference image or video that shows a real person needs the user's consent.
- Sound: optional (it can be switched off)
- Camera move: not offered for this model (describe the move in the prompt)
- Repeatable with a seed: yes
- Director tags (provisional): multishot, i2v
- Recommended pick for: no mode today
- An end frame needs a start frame: without one the request is refused (nothing is charged).
- A start or end frame that shows a real person is not accepted: the clip is not made (nothing stays charged) and the message points to another model.
- A clip to extend that shows a real person is not accepted, whatever the user agreed: the extension is not made (nothing stays charged).
- Renders at 480p or 720p; to get 1080p, upscale the finished clip (one click).

## In its family

The quick newest Seedance: rehearse and publish here, render on the standard model when the take needs its full sharpness.

Same family: Seedance 2.5, Seedance 2.5 Draft, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 Mini, Seedance 1.0 Pro, Seedance 1.0 Pro Fast.
