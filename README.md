# Cocoa Roll Shop · 可可卷铺

A single-file HTML5 canvas game: run a corner cocoa-roll stall and grow it into a city landmark. Pure static, zero dependencies, no build step — served directly by GitHub Pages.

**Play:** https://ree-29lab.github.io/cocoa-roll-shop/

## How to play

Read the order at the window, then make the roll: shave the cocoa, pick the toppings, wrap it, and hand it over before the customer runs out of patience.

- **Campaign** — 8 stages, each stage is one working shift with a coin goal and 3 lives
- **Endless** — unlocked after clearing the campaign; survive as many shifts as possible
- **Shop between shifts** — spend coins on patience upgrades and bigger tips; a permanent trophy shelf raises shop reputation (+10 fame each)
- **Creator mode** — adjust customer patience, lives, coins, and shift length freely; reset all saved data from here

Progress, coins, trophies, and language choice are stored in the browser via `localStorage` (key `cocoa-roll-v1`). Nothing is uploaded anywhere.

## Controls

Mouse or touch — click/tap the buttons and ingredients on screen. The game is written for a 960 × 540 canvas and scales to the window, so it works on both desktop and phones.

Interface language switches between 中文 and English from the main menu.

## Local use

The whole game is one file, so it also runs by opening `index.html` directly in a browser. To serve it over HTTP (for example to open it on a phone on the same network):

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Repository layout

```
index.html   the entire game (HTML + CSS + JS)
```

## Technical notes

- No framework, no bundler, no external CDN — one self-contained HTML file
- Rendering: Canvas 2D at a fixed logical resolution, letterboxed to fit the window
- Sound: generated with the Web Audio API, no audio files
- Assets: all graphics drawn procedurally at runtime, no image files
- Saves: `localStorage` only

## License

Personal project, shared for play and reference.
