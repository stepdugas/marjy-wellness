# Image drafts — NOT APPROVED, NOT PART OF THE SITE

Five draft images generated locally on 2026-09-20 for pages that currently have
no photography. **Nothing here is referenced by any page**, and this folder lives
on the `image-drafts` branch only — `main` and the live site are untouched.

These are here so they can be pulled down on another machine. They are drafts
pending Marjy's review. Do not merge to `main` or reference them from a page
until she has seen them and said yes.

## Provenance

Generated with **FLUX.1-schnell** running locally (ComfyUI, RTX 4070 SUPER).
Schnell is **Apache 2.0**, so its output may be used commercially — this is why
it was chosen over the better-looking FLUX.1-dev, whose license forbids
commercial use. No stock-photo licensing applies and no third-party service
holds any rights.

They are AI-generated, not photographs. None of them depict Marjy or any real
person, and none should ever be presented as a photo of her. Her real
photographs in `images/` remain the only pictures of her on the site.

## The files

| File | Intended for | Size |
|---|---|---|
| `guidance-02-dried-botanicals.png` | `holistic-guidance.html` | 832×1040 |
| `work-01-organizing.png` | `work-with-me.html` — organizing card | 832×1040 |
| `work-02-craniosacral.png` | `work-with-me.html` — craniosacral card | 832×1040 |
| `contact-01-window-sprig.png` | `contact.html` | 1344×768 |
| `hero-01-wide-linen-light.png` | wide band, headline overlay | 1344×768 |

832×1040 matches the 4:5 ratio of the existing photography.

## Known issues

- The set runs **warmer and more golden** than the site's `#faf7f2` ground. Worth
  a corrective pass before any of these ship.
- These are unoptimized PNGs, roughly 1 MB each. Convert to WebP or JPEG before
  putting any of them on a real page.
- `craniosacral-polarity.html` still has **no** usable image; both of its
  candidates were discarded for defects.
