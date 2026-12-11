# Carnival of Cats

**Kitty Creator** — design a cartoon cat, dress it up, and give it something to say.

Plain JavaScript + `<canvas>`, one file, no build step, no dependencies. Open `index.html` in a browser.

## Features

- **Fur** — color, pattern (solid, tabby, spotty, calico, points), white markings (socks, bib, face, tuxedo)
- **Face** — eye color (including odd eyes), nose & inner-ear color
- **Wear** — hats, eyewear, neckwear, outfits, each with its own color
- **Speech bubble** — multi-line, auto-sizes; the cat shrinks to make room
- **Backgrounds** — sunset city, night city, polka dots, or your own: draw it (brush sizes, eraser, fill, undo) and/or upload a photo
- Tail sway, blinking, eyes that follow the pointer, tap for hearts
- "Surprise me" randomizer, random names, save as PNG
- Everything persists in `localStorage`

## How the drawing works

The body and head are each painted onto their own offscreen canvas. Patterns and markings are drawn with
`globalCompositeOperation = 'source-atop'`, so they only land on fur (including the animated tail). The outline
is the union of both layers' alpha, tinted dark and stamped in a 16-step ring behind the cat — no per-shape strokes.
Accessories are just functions that draw on top, so adding one is a single function plus an entry in `SECTIONS`.

Custom backgrounds are two layers: a base (paper color or uploaded photo, cover-fit) and a transparent ink layer
(eraser uses `destination-out`), so you can draw over a photo and clear either independently.
