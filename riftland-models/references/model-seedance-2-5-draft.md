<!-- generated from Riftland's knowledge base: model "seedance-2.5-draft", version 6d9b47adcb8a, checksum 0e410f31. Do not edit. -->

# Seedance 2.5 Draft

The newest Seedance as a draft: a quick, small take that is finished in full quality later without rendering it again.

## Use it for

- Checking a take before paying for the full-quality version
- Long takes whose framing and timing you want to approve first
- The same uses as the standard model, previewed

## Pick something else when

- Extending a clip: drafts don't extend.
- A finished clip in one pass: pick the standard model or the lighter variant.

## Strengths

- The draft keeps the provider's id, so the very same take is finished in full quality. [R]
- Generates sound natively: speech, effects and ambience. [V]

## Watch out for

- The draft itself is a small preview. [R]
- The maker lists the physical plausibility of complex motion and the stability of scenes with several interacting subjects as still needing work. [V]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** Subject, action, scene, lighting and colour, camera, style, quality, then constraints.
- **Length:** Medium: a sentence or two for each part of the order that matters, and nothing more.
- **References:** Name each reference input by its tag, in the order you attached them (@Image1, @Image2, @Video1, @Audio1), and say what each one is for.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Write constraints as plain sentences at the end of the prompt: keep it subtitle-free, do not generate a watermark.
- **Camera:** One camera move per shot, written first inside the shot. If you pick a camera move in Riftland, leave the camera out of the prompt.
- **Several shots:** Write shot blocks with a time range in square brackets for each: Shot 1 [start-end], then the camera move, the action, the position and the audio.
- **Sound and dialogue:** Put sound last inside each shot: the camera move, the action, the position, then the audio. Write speech in double quotes: the woman says "We should go."
- **From a start frame:** Describe the motion, not the picture: the start image is the anchor. Say what moves and how the camera behaves.

Tips:
- Write the prompt you would write for the final take: the finished version is the same take.
- One camera move per shot, one clear action per shot.

Avoid:
- Several actions or several camera moves in one shot.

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
- Resolutions: 480p
- Aspect ratios: 1:1, 16:9, 9:16, 4:3, 3:4, 21:9
- Start frame: optional
- End frame: yes
- Reference inputs: up to 30 images, 10 videos, 10 audio files (named @Image1, @Video1, @Audio1 in the prompt; not with a start or end frame)
- Extend a clip: no
- Edit a clip by prompt: no
- 480p draft finished at 1080p: no
- Real people: a reference image or video that shows a real person needs the user's consent.
- Sound: optional (it can be switched off)
- Camera move: not offered for this model (describe the move in the prompt)
- Repeatable with a seed: no
- Director tags (provisional): i2v
- Recommended pick for: no mode today
- An end frame needs a start frame: without one the request is refused (nothing is charged).
- A start or end frame that shows a person is sent as a reference image instead, and the clip still opens on it: a picture made in Riftland goes as is, a photo the user brought needs their permission of the person shown.
- Renders the 480p draft of Seedance 2.5; finish the same take at 1080p from the result (MCP: draft_of).

## In its family

The standard model previewed: approve the draft, then finish the same take in full quality.

Same family: Seedance 2.5, Seedance 2.5 Flash, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 Mini, Seedance 1.0 Pro, Seedance 1.0 Pro Fast.
