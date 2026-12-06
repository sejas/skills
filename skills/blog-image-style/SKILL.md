---
name: blog-image-style
description: House style for blog post illustrations — hand-drawn pen-and-ink line art on warm off-white paper, monochrome with one muted accent, no text. Use when generating, prompting or reviewing images for a blog post ("make the hero image", "illustrate this post", "image for this section", "what style are my blog images"). Gives the visual rules, a reusable prompt block, sizes, and the generate → review loop. Pair with the gpt-image skill to render.
---

# Blog Image Style

Every illustration in a post should look like it came from the same notebook. This skill is the spec; the `gpt-image` skill renders it.

## Visual direction

- **Medium:** hand-drawn line illustration with a pen-and-ink feel, as if sketched in a notebook.
- **Line work:** thin, uniform stroke (about 1–2 px). Slightly imperfect, human-drawn lines, not vector-perfect. Continuous-line and minimal-line looks are welcome.
- **Palette:** monochrome by default.
  - Background: warm off-white paper, `#FAF7F2` or `#F5F1E8`.
  - Ink: near-black or dark sepia, `#1A1A1A` or `#2B2218`.
  - **At most one muted accent**, used on no more than 10% of the canvas: soft ochre `#C8A66B`, dusty sage `#A8B5A0` or dusty rose `#C9A8A2`. Pick one per image, never several.
- **Mood:** kind, calm, approachable, a little playful. Friendly without being childish. Quiet, not loud.
- **Composition:** lots of negative space. Subject centred or on the thirds. No busy backgrounds.
- **Shapes:** rounded, soft corners, unless the subject needs hard geometry.
- **Texture:** subtle paper grain is fine. No heavy filters.

## References

- Christoph Niemann: wit and minimalism.
- Jean Jullien: bold, simple, friendly line.
- Saul Steinberg: playful continuous-line drawing.
- Quentin Blake, toned down: warmth and imperfect line.

## Avoid

- Photorealism, 3D renders, isometric, low-poly.
- Vibrant, saturated or neon palettes.
- Heavy gradients, glow, lens flare, bokeh.
- AI-slop maximalism: too many elements, busy backgrounds, hyper-detail.
- **Text inside the image** (titles, labels). Text belongs in the post's markup.
- Corporate-Memphis stock illustration with floating geometric shapes.
- Dark backgrounds. These are ink on paper, not screen on dark.

## Sizes

| Use | Ratio | Size |
|---|---|---|
| Hero (top of post, featured image) | 16:9 | 1792 × 1024 |
| Card / social share | 1:1 | 1024 × 1024 |
| Inline section break (rare) | 3:1 | 1536 × 512 |

A post gets one hero plus 2–3 inline illustrations, one for each idea worth seeing. No more.

## Prompt block

Use this as is and replace `<subject>` with the post's concept.

```
A simple, kind, hand-drawn line illustration of <subject>.
Pen-and-ink style on warm off-white paper background (#FAF7F2).
Thin, uniform black ink lines (~1–2px), slightly imperfect and human-drawn, not vector-perfect.
Monochrome with at most one muted accent color used sparingly (soft ochre, dusty sage, or dusty rose).
Friendly, calm, approachable mood. Rounded soft shapes. Generous negative space.
Inspired by Christoph Niemann and Jean Jullien.
No photorealism, no 3D, no gradients, no neon colors, no busy background, no text in the image.
Aspect ratio: <16:9 | 1:1 | 3:1>.
```

## Workflow

1. **Find the one visual metaphor** for each image: the ramp, the fork in the path, the fish trying to climb a tree.
2. **Spell out the composition** in `<subject>`, not just the topic. For example: "one person on a new path, many on the main path, the new path forks off the main one". Vague subjects give generic pictures.
3. **Render** with the `gpt-image` skill: `--size 1792x1024 --quality high` for heroes.
4. **Look at every result** and regenerate if it misses the idea, adds text, or breaks the palette.
5. **If a harmless prompt is rejected by the content filter**, simplify it ("editorial illustration", fewer adjectives) and retry.
6. **Keep the PNG originals** next to the post's drafts. Upload a compressed JPEG (`sips -s format jpeg -s formatOptions 82 in.png --out out.jpg` on macOS).
7. **Every image gets alt text.** Inline images also get a short caption, a few words written by hand.

## Always animated

The style is right, but a still illustration is never the finished product: every image we generate ships with motion.

- **Hero:** must be the post's first block. On sejas.blog the theme animates it forever (a subtle ink "line boil" plus a slow drift), so there's no per-image work. On another site, give it the same kind of motion: subtle, looping, and off under `prefers-reduced-motion`.
- **Inline illustrations:** ship as a two-layer Reveal pair, a base without the key element plus the key element alone on a transparent layer. Make the base with an edit ("Remove X, keep everything else"), but keep the edited pixels only inside a soft mask around the key element. The AI redraws the whole scene slightly, and an unmasked base makes the whole picture reveal. Aim for a reveal layer under ~10% of the image.
- On sejas.blog the full recipe (`tools/make-reveal-layers.py`, block markup) is in `POSTS.md` sections 3 and 5.

## Charts are not images

Comparisons and numbers go in a real HTML table in the post, never in a generated image of a chart. A table inherits the site's type, dark mode and accessibility.
