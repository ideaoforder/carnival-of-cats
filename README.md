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

## Go for a walk (phase 2)

Your kitty walks in place down a scrolling street (it uses whatever background you picked, including your own drawing).
Weird things roll, fly and drift by on three layers:

- **Behind** — small and slow, in the distance (sometimes a whale)
- **Your lane** — cones, hydrants, rubber ducks, bouncing tennis balls, flying fish, toasters, pizza, UFOs…
- **In front** — big and fast, passing between you and the camera

Tap the street, press Space/Up, or hit the Jump button; tap again in the air for a double jump. Getting hit just makes
the kitty dizzy and adds a bonk. There's no game over — the score card counts meters, hops and bonks.

Adding a new weird thing is one function in `DRAW` plus its name in `GROUND_K` or `AIR_K`.

## How the drawing works

The body and head are each painted onto their own offscreen canvas. Patterns and markings are drawn with
`globalCompositeOperation = 'source-atop'`, so they only land on fur (including the animated tail). The outline
is the union of both layers' alpha, tinted dark and stamped in a 16-step ring behind the cat — no per-shape strokes.
Accessories are just functions that draw on top, so adding one is a single function plus an entry in `SECTIONS`.

Custom backgrounds are two layers: a base (paper color or uploaded photo, cover-fit) and a transparent ink layer
(eraser uses `destination-out`), so you can draw over a photo and clear either independently.
