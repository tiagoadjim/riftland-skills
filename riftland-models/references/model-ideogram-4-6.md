<!-- generated from Riftland's knowledge base: model "ideogram-4.6", version 6d9b47adcb8a, checksum ca115289. Do not edit. -->

# Ideogram 4.6

Ideogram's newer model for text, layout and palette, which also edits an image from references.

## Use it for

- Posters and flyers with a headline and supporting lines
- Layouts where each element has a place: title, badge, caption
- Graphics in a brand palette given as colour names or hex codes
- Changing the text or the layout of a design you upload
- A design that keeps a character or a product from a reference

## Pick something else when

- Keeping one character across many images: pick a character (LoRA) model.
- Vector files or transparent backgrounds: pick a model that exports them.
- Photoreal scenes with no words in them: pick a photoreal model.

## Strengths

- Strong at rendering text and controlling layout and palette, as in the maker's earlier model. [V]
- Edits from several images, with stronger character and colour fidelity than before. [V]

## Watch out for

- In an edit the first reference is the image that changes and the others only guide it, so put the source first. [V]
- New in the catalog and no independent test was found yet: check the text of every result before you use it. [R]

Evidence marks: [V] the vendor's own claim; [I] an independent report; [R] what Riftland's catalog or pipeline enforces.

## How to prompt it

- **Order:** One sentence for the whole image, then the style (look, light, medium, palette), then each element with where it sits. For text, give the exact words in quotes and then their styling.
- **Length:** A structured description of a few sentences, one per element. Detail in the layout matters more than adjectives.
- **Exact words:** Put the literal string in quotes, then its styling and place: the headline "GRAND OPENING" in heavy condensed letters, white, upper third, centred.
- **Changing an image:** Name what changes in the first image and say that everything else stays the same: replace the headline with "SUMMER SALE" in the same lettering, keep the layout, the colours and the photo unchanged.
- **References:** The first image is the one that changes; the other images guide it. Say what each one gives: the character, the product, the palette.
- **Leaving things out:** Riftland sends no separate exclusion field for this model. List the elements you want and leave the rest out.

Tips:
- Give each element a place: left third, upper right corner, centred under the title.
- Name the colours, or give hex codes, so the palette is fixed.
- For an edit, put the image to change first and say what each other image is for.

Avoid:
- A single run-on sentence that mixes layout, text and style.
- An edit that does not say what stays: the model may redraw more than you meant.

## Examples

**Ask:** A poster for a jazz night with the date and place.

```text
A vintage-style concert poster for a jazz night. Style: screen-printed look, warm cream paper, deep teal and mustard palette. Elements: a saxophone silhouette in the centre; the title "JAZZ AT THE HARBOUR" in heavy condensed letters across the upper third, mustard; a line "Friday night, Pier Hall" in small teal capitals at the bottom, centred.
```

**Ask:** Change the headline on my flyer to say SUMMER SALE.

```text
Replace the headline with "SUMMER SALE" in the same lettering, colour and position. Keep the layout, the photo, the logo and the other lines of text unchanged.
```

The flyer is the first image; the change and what stays are both stated.

From the vendor's own guide:

- "A cinematic 35mm film photograph of a lone wooden sailboat on a glassy lake at sunset, the boat on a right-third vertical with the horizon at the lower third, in a cool muted blue palette."

## Facts

- Reference images: up to 5
- Can change an existing image: yes
- Aspect ratios: 1:1, 4:5, 16:9, 9:16, 4:3, 3:4, 21:9
- Speed: normal
- Repeatable with a seed: yes
- Director tags (provisional): typography, design, edit
- Recommended pick for: no mode today

## In its family

The Ideogram to pick for new work: the same text-and-layout strength as the earlier sibling, plus edits from references.

Same family: Ideogram 4.
