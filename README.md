# 🧱 Lego Builder

A 3D browser-based building game where you can create colorful brick worlds, expand your baseplate, and practice multiplication as you build.

**[Play Lego Builder online](https://ejohnwood.github.io/lego-builder/)**

![Lego Builder gameplay showing colorful bricks and a blocked placement preview](docs/gameplay.png)

## Features

- 🧱 18 brick choices, including standard bricks, slabs, a slope, a fence, and themed presets
- 🎨 20 brick colors plus a customizable baseplate
- ✅ Collision-aware placement with a red preview when a brick is blocked
- ↩️ Undo and redo for building, deletion, expansion, and baseplate changes
- ♾️ Expandable baseplates for larger creations
- 💾 Browser saves plus JSON import and export
- ✖️ Multiplication challenges after every 10 placed bricks

## Controls

### Building

| Action | Control |
|---|---|
| Place brick | Left click |
| Delete brick | Ctrl + click |
| Rotate selected brick | R |
| Expand baseplate | Click an edge tab or use the direction buttons |

### Camera

| Action | Control |
|---|---|
| Orbit | Click + drag |
| Zoom | Scroll wheel |

### History

| Action | Control |
|---|---|
| Undo | Ctrl + Z |
| Redo | Ctrl + Y or Ctrl + Shift + Z |

## Run Locally

Clone or download the repository, open a terminal in the project folder, and start a small local server:

```powershell
python -m http.server 8765
```

Then open [http://127.0.0.1:8765](http://127.0.0.1:8765) in your browser. Press `Ctrl+C` in the terminal when you are finished.

You can also open `index.html` directly, although a local server is more reliable across browsers.

## Saving Your Builds

- **Save to Browser** stores one build in the current browser on the current device.
- **Load from Browser** restores that saved build.
- **Export** downloads your creation as a JSON file that you can back up or share.
- **Import** loads a previously exported JSON file.

Browser storage can be cleared by privacy settings or browser cleanup, so export important builds as files.

## What’s New

The latest building-controls update adds:

- Camera orbiting without accidental brick placement
- Undo and redo buttons and keyboard shortcuts
- Collision prevention for overlapping bricks
- Red ghost previews and a blocked cursor for invalid placement

## Technology

Lego Builder is a single-page project built with [Three.js](https://threejs.org/). It has no build step or package installation.

Three.js and OrbitControls currently load from a CDN, so the game requires an internet connection even when it is served locally.

## Browser Support

A current desktop version of Chrome, Edge, Firefox, or Safari is recommended. The game is playable in modern mobile browsers, but its controls and interface are currently designed primarily for mouse and keyboard.
