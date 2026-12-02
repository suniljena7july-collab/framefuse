# FrameFuse

A photo collage maker that runs in the browser. One static HTML file, no build step, no dependencies.

## Features
- Template start screen with layout presets and ready-made styles
- 12 collage layouts; sizes 1:1, 4:5, 9:16, 16:9
- Photo library, drag to reposition, zoom per frame
- 9 filters (all photos or a single frame)
- Frame styles: Clean, Shadow, Border, Polaroid
- Text and emoji stickers
- Background colors, spacing and corner controls
- Undo and redo
- Export to PNG (touch and hold the image to save)
- Installable app icon (manifest + icon files in the repo root)

## Run locally
Open `index.html` in a browser, or serve the folder:

    npx serve .

## Deploy
- **Vercel:** import the repo, framework preset "Other", no build command, output directory `.`
- **GitHub Pages:** Settings > Pages > Deploy from branch > `main` / root

## Notes
Photos and exported designs live in memory only and reset on reload.
