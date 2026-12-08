<!-- generated from Riftland's knowledge base: technique "references-and-roles", version 6d9b47adcb8a, checksum 3630b300. Do not edit. -->

# References and their roles

A reference can be the subject, the style, the layout, a motion, a sound or a start frame: say which, in the order you pass them.

Applies to: image, video.

## Rules

1. Decide what each reference is for: the subject to keep (a face, a product), the style to follow, the layout or structure to build on (a sketch), the start or end frame of a video, or, for a video, a motion or camera to follow (a reference video) and a voice, a song or a sound (a reference audio). One reference, one job.
   - Why: A picture that could be either style or subject leaves the model to guess.
2. Name each reference's role in the prompt, by position or label: Image 1 is the product photo, Image 2 is the style reference; or Image A for the pose and Image B for the art style. In `generate_video` the names are tags by position: @Image1, @Image2… for `reference_images`, @Video1… for `reference_videos` and @Audio1… for `reference_audios`, in the order you pass them; Riftland sends them to the model as written.
   - Why: The GPT Image, Nano Banana, FLUX and Seedream vendors all advise naming references by index and role; in a video the tag is the position the model receives.
3. Order matters. In an image, a saved character's image goes first; your own references follow in the order you listed them; images from @tag elements come after. In a video with reference inputs, your images come first, in your order, and the character and @tag elements follow as the next @Image tags. Write the names in that order.
   - Why: That is the order Riftland sends them in.
4. In `plan` and `create`, pass references as a list of file and role: reference (the look, product or face to follow), start_frame or end_frame (first or last frame of a video; a lone reference of a video is its first frame). In `generate_image` the list is `reference_images`. In `generate_video` either the frames `start_image` and `end_image`, or the reference inputs `reference_images`, `reference_videos` and `reference_audios`: never frames and references together.
5. Pass an earlier result by its id (job_…, job_…#2 for its second image, or ast_…). Never download a result to upload it again. A public URL or an upload id works too.
6. Do not expect an exact copy. References steer the result but do not guarantee identity, a logo or a label to the pixel, so look at the result and say what must stay exact. When it must be exact, change the picture around it instead (see product photography).
   - Why: The Seedream vendor says it in so many words; the Nano Banana vendor lists character consistency as one that may vary.
7. Keep the number sensible. Riftland takes up to eight references on an image request, but each model has its own limit, and some take none or use them only as a style guide. A video model's limit is per kind (images, videos, audio files) and some take none: `models_explore` lists it as `refs`. Check the model's facts before sending many.
8. Saved characters and elements are references too: `character_id` adds the character's image, and an @tag written in the prompt adds that element's images and its description.
9. A photo of a real person that the user brought needs their confirmation that they have the person's permission. The studio tools that take a likeness, and `generate_video` with reference images or videos on a model marked `likeness`, ask for `consent`: ask the user, never assume it.

## Do and don't

- Don't: Make something like these three pictures.
  Do: Image 1 is the sneaker to keep exactly: shape, laces and logo. Image 2 is the mood: pastel studio, used only for light and colour. Put the sneaker from Image 1 on a pastel pedestal lit like Image 2.
- Don't: Make a video with these files.
  Do: @Image1 is the dancer to keep: her face, hair and red dress. She follows the moves of @Video1 to the beat of @Audio1 on a rooftop at sunset, the camera circling her slowly.

## Checklist

- [ ] Does each reference have one job?
- [ ] Does the prompt name each one by position or label?
- [ ] Are they listed in the order the prompt uses?
- [ ] Did you say what must stay exact?

## See also

- `technique:consistency`: Keeping a character, a product or a brand the same
- `technique:editing-and-changes`: Editing and changing a result
- `technique:product-photography`: Product photography looks
- `technique:image-to-video`: Image to video
