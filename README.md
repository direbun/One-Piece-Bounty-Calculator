# Bounty calculator

A bounty calculator and wanted poster maker for pirate-themed D&D 5e games.

Each character's bounty is **Power** plus **Threat**:

- **Power** comes from level, ability scores, devil fruit tier and type (with awakening), and haki abilities by tier. Stacking more abilities gives less each time, and some combinations unlock synergies.
- **Threat** comes from a ledger of reported deeds, secret knowledge and allegiances.

Political status then applies: Suppressed (the government hides the true figure) reduces the published bounty, and Warlord stamps FROZEN on the poster. The poster always shows the live figure.

## Features

- Upload a photo for each character, then drag, zoom and tone it on the poster
- Download the poster as a PNG
- Export the whole crew, or a single character, as a JSON file, and import it on any device
- Every formula constant can be changed in the Tuning panel
- Everything is stored in your browser (localStorage). Export a crew file to back it up.

## Hosting on GitHub Pages

1. Create a repository and add `index.html` and the `font` folder exactly as they are in this zip.
2. In the repository, go to Settings > Pages and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site will be live at `https://<your-username>.github.io/<repo-name>/`.

The page is a single HTML file with no build step. It loads Rye and Source Sans 3 from Google Fonts and uses the bundled Vertiky font for the bounty figure.

## Crew file format

```json
{
  "format": "op-bounty-crew",
  "version": 2,
  "mode": "clean",
  "tune": { "...": "formula constants" },
  "chars": [ { "name": "...", "level": 5, "stats": [14,12,13,10,10,15], "...": "..." } ]
}
```

A single-character file uses `"format": "op-bounty-character"` with a `char` object. Imports are checked and cleaned before they're loaded, and photos are kept only if they're embedded image data.

## Credits

- **Vertiky font** by AmruID, from [1001fonts](https://www.1001fonts.com/vertiky-font.html), under the 1001Fonts Free For Commercial Use license.
- The poster tools (photo upload, drag, zoom and filters) were inspired by [YuskaWu/one-piece-wanted-poster](https://github.com/YuskaWu/one-piece-wanted-poster) (MIT). That project's images are not used here. The poster design in this project is original and drawn in code.

This is a fan-made tool for tabletop play and is not affiliated with the owners of One Piece.
