# Watchpost

A self-playing 3D isometric tower defense in a single HTML file, in the dithered
black-and-white look of Command Canvas, set in a modern improvised-military world.

An AI commander holds a dusty wadi FOB and its radio mast against hostile infantry,
sappers and technicals. You can take over at any time.

This is a **milestone 1 slice**: one land, two defenses, a short road, and four
enemy types. It is a derived work of [Cinderwatch](https://github.com/kevintngo/cinderwatch)
by kevintngo (MIT). The visual language — Bayer 8×8 ordered dither, four gray
levels, 2× nearest integer dots, IBM Plex Mono HUD — comes from Command Canvas,
the Node RTS project. This game does not include Command Canvas nodes, doctrine,
or wire graphs.

**Working title.** Not published; there is no GitHub repo yet.

## What is in it

- **Two defenses, three levels each**, built on pads: a sandbag MG nest (fast fire, hits air and ground) and a potato-cannon / mortar pit (slow splash, ground only).
- **Four enemy types:** riflemen, runners, sappers, and technicals, plus a gun-truck on wave 5.
- **One land:** Dust Wadi. After a gun-truck wave the slab can still crumble and rebuild a new road in the same land.
- **Light as a signal, not a bonfire.** A radio mast and work lamps, read as luminance through the dither.
- **The Command Canvas dither, in color.** The 3D view is drawn at half resolution, Bayer-8 ordered-dithered per RGB channel to 16 levels, then upscaled 2× nearest so each dither dot is a 2×2 screen pixel. The look is a golden-hour dusty wadi: tans, olive drab, sky/steel blues, and warm muzzle-flash oranges, with a light warm grade. Tilt-shift, heavy bloom and grain are off so the dots stay crisp. The HUD is drawn on top in IBM Plex Mono with matching golds, friend blue and enemy red.
- **No asset files.** Every model is generated in code.
- **Small comforts.** The first time each enemy appears, a line says what it does. Your best wave and mute setting are remembered.

## Controls

The game needs no input. Your first command puts you in charge, and the AI commander stays out until you hand the battle back.

| Input | Action |
| --- | --- |
| Hover a pad or tower | Highlight it and show its range |
| Click or tap an empty pad | Open the build menu |
| Click or tap a tower | Upgrade or sell |
| `1` or `2` | Pick MG nest or mortar pit |
| `U` | Upgrade the hovered or selected tower |
| `X` | Sell the selected tower (press twice to confirm) |
| `Space` | Call the next wave early |
| `C`, or click the commander plate | Hand command back to the AI, or take it |
| `M` | Mute (remembered for next time) |
| `P` | Pause; you can still look around and build |
| `Tab` | Game speed: 1x, 2x, 3x |
| Mouse wheel or trackpad pinch | Zoom toward the pointer |
| `+` and `-`, or the buttons in the corner | Zoom in and out |
| Drag the ground, arrow keys or `W` `A` `S` `D` | Move the view |
| Double-click the ground | Zoom in there; again to zoom back out |
| `F`, `0`, or the Follow the fight button | Hand the view back to the camera |
| `Esc` | Close the menu |
| Gamepad | Stick or D-pad selects a pad, A opens and confirms, B closes, X upgrades, Y calls the next wave |

Browsers keep audio off until a gesture, so the first click, tap or key press turns the sound on.

### On a phone or tablet

The game plays in portrait and in landscape. Tap a pad to build, pinch or use +/− to zoom, and use the buttons along the bottom for pause, speed and sound. Layout keeps clear of notches and home indicators.

## Run it

Open `index.html`. It works from `file://` with no server, no build step and no network.

## Build it

```bash
python3 tools/build.py
```

This joins `src/*.js` into `index.html`, inlines three.js from `vendor/`, and embeds IBM Plex Mono from `fonts/`.

## Layout

| Path | Contents |
| --- | --- |
| `index.html` | The built game |
| `src/00-util.js` | Math, random numbers, noise |
| `src/10-gfx.js` | Procedural textures, the lit material, the geometry builder |
| `src/20-post.js` | Renderer and Command Canvas Bayer-8 dither / 2× nearest upscale |
| `src/29-biome.js` | Dust Wadi: palette, light and weather |
| `src/30-layout.js`, `31-terrain.js`, `32-props.js`, `33-flora.js` | Road, pads, FOB, radio mast, scenery |
| `src/40-fx.js`, `41-weather.js` | Lights, particles, weather |
| `src/50-rig.js`, `51-bestiary.js` | Instanced soldiers, technicals, leftover unused kits |
| `src/60-towers.js`, `61-monsters.js`, `62-game.js` | Defenses, enemies, waves and the AI commander |
| `src/70-pixelfont.js`, `72-ui.js` | Icon bits, IBM Plex Mono HUD, input |
| `src/80-audio.js` | Synthesized sound |
| `src/90-main.js` | Camera and main loop |
| `tools/` | Build script and test tools |
| `shots/` | Verification screenshots |
| `fonts/` | IBM Plex Mono (SIL OFL 1.1) |

URL flags, for example `index.html#seed=4&fps=1`, match Cinderwatch (`seed`, `ff`, `fps`, `manual`, `noscale`).

## Credits and license

[MIT](LICENSE). Copyright (c) 2026 kevintngo, retained from Cinderwatch. This repository is a derived work of [Cinderwatch](https://github.com/kevintngo/cinderwatch). The build includes [three.js](https://threejs.org) r170, also MIT ([notice](vendor/LICENSE-three.txt)). IBM Plex Mono is © 2017 IBM Corp., SIL OFL 1.1 ([notice](fonts/OFL.txt)). The dither matrix and four-tone levels follow Command Canvas (`V7_BAYER`, levels 4 / 62 / 150 / 236).
