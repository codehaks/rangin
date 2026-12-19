# Rangin

**Try it: https://codehaks.github.io/rangin/**

Rangin (رنگین, "colourful") is a drawing and colouring app for kids that runs in the browser. It aims to be simpler and more fun than MS Paint and easy to use with a mouse. You can also open a colouring page and fill it in without the paint leaking out.

There is nothing to install and no account to make. Open the link and start drawing.

## What it does

- **Colouring pages that don't leak.** Open any line-art picture and fill it with the paint bucket. Small gaps in the outlines are closed automatically, so the colour stays inside the shape. **Stay inside** keeps brush strokes inside the lines too.
- **Brushes.** 14 brush styles (pen, marker, crayon, airbrush, glitter, neon, rainbow and more) in 9 sizes. **Steady hand** smooths shaky mouse lines, and **Free hand** follows the mouse exactly.
- **Shapes.** All of MS Paint's shapes (lines, curves, ovals, rectangles, triangles, diamonds, polygons, arrows, stars, speech bubbles) plus picture stamps such as a sun, house, tree, cat, boat and heart. Draw roughly and hold the button to snap the shape neat. Shapes can be moved, resized, turned, flipped, copied and recoloured. Choose **Outline** or **Solid** for empty or filled shapes.
- **Colours.** Six colour themes (Rainbow, Pastel, Nature, Ocean, People, Neon), nine shades of every colour, and a colour picker that takes a colour from the drawing.
- **Fill styles.** Solid, soft gradient, rainbow, dots, stripes and glitter.
- **Stickers and words.** Place emoji stickers and type text you can move and resize.
- **Pixel art.** A square grid you paint one cell at a time.
- **Select.** Cut out part of the picture with a rectangle or free-form shape, then move, copy or paste it.
- **Page.** Plain, squared or dotted paper. Drag the page edges to resize it, or press **Landscape** to widen a tall picture while keeping it centred. Mirror drawing and a snap grid are also available.
- **Undo everything.** Undo and redo, also with right-click or Ctrl+Z.

## Saving

Drawings save automatically in your browser and can be found under **My drawings**. Nothing is uploaded: the drawings stay on your computer. **Download** saves the picture as a PNG.

Drawings are tied to the browser and the address you use. Clearing the browser's site data removes them, so download the ones you want to keep.

## Layout

- The top bar holds the file buttons, the colour theme, shades, brush sizes and the shape buttons.
- The tools are in the column on the right, and the colours and brush styles in the panel beside it.
- **Aa** switches the button words on or off.
- **Settings** (the gear) lets you put the tool bar and the colour panel on either side, and tune gap closing, steady-hand smoothing and shape snapping.

## Keyboard

| Key | Action |
|---|---|
| Ctrl+Z / Ctrl+Y | Undo / redo |
| `[` `]` | Smaller / bigger brush |
| `+` `-` | Zoom in / out |
| `0` | Fit the page |
| Space + drag | Move around the page |
| Delete | Delete the selected shape |
| Ctrl+C / Ctrl+X / Ctrl+V | Copy / cut / paste |

## How it is built

Rangin is one self-contained `index.html` with plain HTML, CSS and JavaScript: no libraries, no build step and no server. Painting uses stacked canvas layers. Colouring pages are split into an outline layer, which the fill reads to find its edges, and a paint layer underneath.

To run it locally, open `index.html` in a browser.
