# 🐱 Meowty's Miumiu

*Entropy, but make it adorable.*

A cat rendered entirely in ASCII, assembling itself from noise on load. One HTML file, zero dependencies, no build step. Somewhere, a bundler is weeping.

## The premise

Pixels are a solved problem. Characters are a choice. Every glyph on screen begins as a digit, degrades into random symbols, then resolves into the character the image actually demands, in the image's own colour. Order, extracted from chaos, at 60 frames per second.

It is also a cat making a heart with its paws. Intellectual rigor and sentimentality are not mutually exclusive.

## Features

- **Cipher build:** a three-stage decrypt per character: digit, noise, resolution.
- **Pulsing heart:** the centre prints a message and a tiny cat face. Restraint was considered and rejected.
- **Press-and-hold dent:** the picture deforms like paper under a finger, then springs back. Physics, applied to something that did not need physics.
- **Zoom and pan:** wheel, pinch, double-click, or buttons.
- **Inspect mode:** hover any character to read its ASCII code. Transparency for the curious.
- **Replay:** because watching it once is for amateurs.

## Controls

| Action | Input |
|---|---|
| Zoom | Wheel / pinch / `+` `−` |
| Pan | Drag while zoomed in |
| Quick zoom | Double-click |
| Dent | Press and hold |
| Inspect | Hover |
| Restart | `Replay` |

## Stack

Vanilla HTML, CSS and JavaScript. Canvas 2D. Pointer Events. Nothing else, deliberately.

## License

MIT. Take it, learn from it, do better.
