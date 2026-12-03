# NEON MAZE 2.8 — Mazing Tower Defense

NEON MAZE is a browser-based tower defense game. This repository contains the game entry point, project documentation, and the external audio files used by the soundtrack.

## Running the game

1. Download or clone the repository.
2. Keep the project folder structure unchanged.
3. Open `NeonMaze.html` in a modern web browser.

The soundtrack is loaded from `assets/audio/` using relative file paths. **Do not move, rename, or remove the audio files or the game may not be able to load its music.**

If you are hosting the game online, upload the contents of this project folder to the repository root and make sure the `assets/audio/` directory is included.

## Controls

| Key | Action |
|---|---|
| `1–9` | Select structures from the arsenal |
| `Q / W / E / R / Y / G / T / O` | Select command abilities |
| `C` | Change the selected tower's target priority |
| `I` | Open or close Research & Development |
| `L` | Toggle performance mode |
| `Space` or `P` | Pause or resume |
| `F` | Toggle normal / double game speed |
| `U` | Upgrade the selected tower |
| `S`, `Delete`, or `Backspace` | Sell the selected tower |
| Right-click or `Esc` | Cancel the current selection |

On touch-screen devices, the game can be controlled directly through the browser's pointer input.

## Project structure

```text
NEON_MAZE_2_8_GITHUB/
├── index.html
├── README.md
├── CREDITS.md
└── assets/
    └── audio/
        ├── brendon_ambient_1_mild.ogg
        ├── ...
        └── timbeek_the_story_continues.ogg
```

The `assets/audio/` directory contains the 16 OGG soundtrack files used by the game.

## GitHub Pages

To publish the game with GitHub Pages:

1. Upload the contents of this folder to the root of your repository.
2. Open the repository's **Settings → Pages** section.
3. Select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder.
5. Save the settings and wait for the deployment to finish.

Keep the relative paths and folder names unchanged.

## Notes

- This project is designed to run in a modern browser.
- The soundtrack is stored as separate OGG files rather than embedded in `index.html`.
- This repository structure is intentional: `index.html` requires the accompanying `assets/audio/` directory for the soundtrack.
