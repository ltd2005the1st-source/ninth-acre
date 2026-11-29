# Ninth Acre Flowers

A one-page website for Ninth Acre, a small flower farm on the stony ninth acre of an old pear orchard (est. 2016).

Open `index.html` in a browser to view it. It needs an internet connection for its fonts (Google Fonts) and motion libraries (GSAP 3.12.5 with ScrollTrigger, Lenis 1.1.13), which load from CDNs.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole site: markup, styles and scripts in one file |
| `flowers/` | Watercolor flower heads, sprigs and leaves used by the "living bouquet" in the hero |
| `notes/image-list.md` | The photos the site still needs, with the code shown on each placeholder box and minimum sizes |
| `notes/image-prompts.md` | Image-generation prompts for every placeholder photo |

## Adding photos

Most image boxes are placeholders labelled with a code (H1, S1, P1 and so on). To fill one, add the photo to the repo and put its path in the `IMAGES` map in the page script inside `index.html`.

The bouquet's flowers are set in the `HEADS` and `SPRIGS` arrays in the same script.

## Publishing

The site is static, so any static host works. On GitHub Pages: Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.
