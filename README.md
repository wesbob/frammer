# Shed Framer

A pencil-and-paper 3D framing planner for simple builds like sheds and lean-tos.

**Try it:** https://wesbob.github.io/frammer/

![Shed Framer screenshot](thumb.png)

## What it does

- Real big-box lumber: actual dimensions (a 2x4 is 1-1/2" x 3-1/2") and the stock lengths you'll find at Home Depot or Lowe's, from 2x4 up to 2x12, plus 4x4 and 6x6 posts.
- Framing only: walls with studs, plates, door and window openings with headers, floor framing, and roof rafters with plumb cuts and birdsmouths at the pitch you choose.
- Drag boards around, snap them to each other, lift them, and measure with the tape tool.
- Spin, pan and zoom the model, or jump to top, front and side views.
- A cut list and shopping list for everything in the build.
- Save builds in your browser, or export a `.json` file and import it later.

## Running it

It's a single `index.html` with no build step. Open it in a browser, or serve the folder with any static server. Three.js loads from the jsDelivr CDN, so you need an internet connection.

Saved builds live in your browser's local storage, so they stay on the device and browser you saved them in. Use **File ▾ Export** to move a build somewhere else.

## Disclaimer

Shed Framer is a planning sketch tool, not an engineering tool. Check spans, loads and local building codes before you build.

## License

[MIT](LICENSE)
