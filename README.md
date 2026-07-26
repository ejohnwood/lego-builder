# Lego Builder

A 3D browser-based building game where you can create colorful brick worlds, expand your baseplate, and practice multiplication as you build.

**[Play Lego Builder online](https://ejohnwood.github.io/lego-builder/)**

![Lego Builder gameplay showing colorful bricks and a blocked placement preview](docs/gameplay.png)

## How to Play

1. Choose a brick type and color in the **Build** panel.
2. Move the preview over the baseplate and click or tap to place the brick. A red preview means the position is blocked.
3. Keep building, edit existing bricks, expand the baseplate, and save or export your creation.

## Features

- A varied catalog of standard bricks, plates, special pieces, and themed blocks
- A colorful brick palette and customizable baseplate
- Collision-aware placement with a red preview when a brick is blocked
- Selection tools for moving, rotating, recoloring, duplicating, and deleting bricks
- Undo and redo for building, editing, expansion, and baseplate changes
- Expandable baseplates for larger creations
- Clear, cloudy, rain, and snow atmosphere settings
- Browser saves plus JSON import and export
- Multiplication challenges that appear as you build
- Touch-friendly controls for phones and tablets

## Interface Guide

| Panel | What it does |
|---|---|
| **Build** | Choose a brick, pick its color, and rotate it before placement |
| **Edit** | Change the selected brick's position, rotation, color, or create a copy |
| **World** | Change the atmosphere or baseplate, expand the building area, manage history, and control the camera |
| **Save** | Save in your browser or import and export build files |

## Desktop Controls

### Building and Editing

| Action | Control |
|---|---|
| Place brick | Left click |
| Delete brick | Ctrl + click |
| Rotate brick preview | R |
| Select an existing brick | Shift + click, or turn on Select mode |
| Edit the selected brick | Use the Edit panel |
| Clear the current selection | Use Clear in the Edit panel or press Escape |
| Expand the baseplate | Click an edge tab or use the direction buttons |

### Camera and History

| Action | Control |
|---|---|
| Orbit camera | Click + drag |
| Zoom | Scroll wheel |
| Reset, use top view, or fit the build | Use the Camera controls in the World panel |
| Undo | Ctrl + Z |
| Redo | Ctrl + Y or Ctrl + Shift + Z |

## Mobile Controls

Tap **Tools** to open the Build, Edit, World, and Save panels. The bottom action bar keeps the most common building controls within reach.

| Button | Action |
|---|---|
| **Rotate** | Turn the current brick before placing it |
| **Select** | Choose an existing brick to edit |
| **Delete** | Toggle touch deletion mode |
| **Undo / Redo** | Move backward or forward through recent changes |

![Lego Builder mobile interface with the tools drawer and action bar](docs/mobile-gameplay.png)

## Building Tips

- Watch the placement preview: red means another brick or part of the world is in the way.
- Use Shift + click on desktop, or Select on mobile, when you want to modify an existing brick.
- Use **Fit Build** in the World panel if your creation moves out of view.
- Export important creations so you have a file outside the browser.
- Press Escape if you want to leave selection mode and return to building.

## Saving and Exporting

- **Save to Browser** stores one build in the current browser on the current device.
- **Load from Browser** restores that saved build.
- **Export** downloads your creation as a JSON file that you can back up or share.
- **Import** loads a previously exported JSON file.

Exported files include the baseplates and each brick's type, color, position, and rotation. Browser storage can be cleared by privacy settings or browser cleanup, so keep exported copies of important builds. Before importing an older file after a major game update, keep the original file as a backup in case the available brick catalog has changed.

## Math Challenges

A multiplication question appears after every 10 bricks you place. Enter the correct answer to dismiss the challenge and continue building. These short breaks are designed to add multiplication practice without interrupting every placement.

## Run Locally

Clone or download the repository, open a terminal in the project folder, and start a small local server:

```powershell
python -m http.server 8765
```

If Windows does not recognize `python`, try:

```powershell
py -m http.server 8765
```

Then open [http://127.0.0.1:8765](http://127.0.0.1:8765) in your browser. Press `Ctrl+C` in the terminal when you are finished.

You can also open `index.html` directly, although a local server is more reliable across browsers.

## Troubleshooting

| Problem | What to try |
|---|---|
| The page is blank or the 3D scene does not load | Check your internet connection; Three.js loads from a CDN |
| The local server command is not recognized | Try the `py` command shown above |
| A browser save is missing | Use the same browser, device, and exact site address where it was saved |
| You are stuck in selection or deletion mode | Press Escape on desktop or tap the active mode button on mobile |
| An imported file will not load | Confirm that it is an unmodified JSON file exported by Lego Builder |

## Technology

Lego Builder is a single-page project built with [Three.js](https://threejs.org/). It has no build step or package installation.

Three.js and OrbitControls currently load from a CDN, so the game requires an internet connection even when it is served locally.

## Project Structure

```text
lego-builder/
|-- index.html        Game interface
|-- game.js           Building, editing, camera, and save logic
|-- style.css         Desktop and mobile styling
|-- docs/             README screenshots
|-- LICENSE           MIT License
`-- README.md         Project guide
```

## Browser Support

A current version of Chrome, Edge, Firefox, or Safari is recommended. Desktop browsers support mouse and keyboard controls, while modern mobile browsers use the touch-friendly action bar and collapsible tools drawer.

## License

This project is available under the [MIT License](LICENSE).

Lego Builder is an independent fan-made project and is not affiliated with, sponsored by, or endorsed by the LEGO Group. LEGO® is a trademark of the LEGO Group.
