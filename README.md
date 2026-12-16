# Pixel Siege 3D — Render setup

This folder contains the game and the files needed to run it as a Render Web Service.

## Render settings
- New + → Web Service
- Connect the GitHub repository containing these files
- Runtime: Node
- Build Command: `npm install`
- Start Command: `npm start`

Do not deploy this version as a Static Site; it uses the Node start command.

The game is served from `index.html`. Three.js, Tailwind CSS, and fonts are loaded from their existing CDN links in the HTML file.
