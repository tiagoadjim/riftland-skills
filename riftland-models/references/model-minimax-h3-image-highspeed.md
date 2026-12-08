<!-- generated from Riftland's knowledge base: model "minimax-h3-image-highspeed", version 6d9b47adcb8a, checksum bfe8adc7. Do not edit. -->

# MiniMax H3 Image Highspeed

The faster MiniMax image model: the same inputs and the same layout and text strengths, for quick rounds and volume.

## Use it for

- Quick rounds of a poster or a layout before the final version
- Many variations of one design
- Iterative edits of an image you upload
- Product and marketing visuals with a set layout

## Pick something else when

- One character across a series: pick a character (LoRA) model.
- Vector files or transparent backgrounds: pick a model that exports them.
- A final where every detail counts: render it on the full sibling.

## Strengths

- The maker's faster variant, with the same inputs and limits as the full model. [V]
- Follows counts, positions and layouts closely, and renders long text. [V]

## Watch out for

- No prompting guide from the maker was found and no independent test yet: the advice here is general technique, so check the text of every result. [R]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** The subject first, then where each element sits, then the style, light and palette. No vendor guide was found, so this is general image technique.
- **Length:** A few sentences, one per element. Counts and positions are worth stating: the model follows them closely.
- **Exact words:** Put the exact words in double quotes and say where they go and how they are set: the headline "FRESH ROAST" in bold black capitals across the top.
- **Changing an image:** Say what to change in the first image and that everything else stays the same: replace the label text, keep the bottle, the light and the background unchanged.
- **References:** The first image is the one an edit changes; say what each other image gives: the product, the person, the setting.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. Describe what you want, and keep any exclusion to one short plain sentence.

Tips:
- State counts and positions plainly: three cups in a row, the logo in the lower right corner.
- For a poster or an infographic, list each block of text in quotes with its place.
- To merge several subjects, say which reference gives each one.

Avoid:
- A vague layout when the placement matters: say where each element goes.
- Several unrelated changes in one edit: do them one by one.

## Examples

**Ask:** A poster for my coffee shop's new roast with the name and the date.

```text
A bold poster for a coffee roast launch. A paper coffee bag in the centre on a warm orange background, three roasted beans in a row below it. The headline "FRESH ROAST" in heavy black capitals across the top; the line "Saturday, Old Mill Café" in small black letters at the bottom, centred. Flat graphic style, soft shadow under the bag.
```

Riftland wrote this example from general image technique applied to this model (no vendor guide was found, so it is not a form the maker published). The count, the places and the quoted words are all stated.

**Ask:** Put my product next to the model in my lifestyle photo.

```text
Place the glass bottle from the second image in the woman's right hand in the first image, label facing the camera. Keep her pose, her face, the light and the background unchanged.
```

Riftland wrote this example from general image technique applied to this model (no vendor guide was found, so it is not a form the maker published). The first image is the one that changes; the second gives the product.

## Facts

- Reference images: up to 10
- Can change an existing image: yes
- Aspect ratios: 1:1, 4:5, 16:9, 9:16, 4:3, 3:4, 21:9
- Speed: fast
- Repeatable with a seed: no
- Director tags (provisional): typography, design, edit
- Recommended pick for: no mode today

## In its family

The quick MiniMax image model: iterate here, then render the chosen version on the full sibling with the same prompt.

Same family: MiniMax H3 Image.
