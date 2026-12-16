# RoomCraft
A frontend-only interactive 2D interior planner built with React, HTML, CSS, JavaScript and SVG. No backend, API key or database required.

## Run locally
Install Node.js 20.19+ or 22.12+ and open this folder in VS Code.
```sh
npm install
npm run dev
```
Open the local URL printed in the terminal.

## Features
Furniture catalog, drag-and-drop, editable size/rotation/colors, room templates, undo/redo for layout edits, estimated INR budget, local saved designs, PNG export, responsive layout and dark mode. Prices are illustrative. Saved designs stay in the current browser. Furniture is represented by schematic 2D shapes, not realistic 3D models.

## Build and deploy
Run `npm run build` to generate `dist`. On Vercel import the GitHub repository, choose Vite, use `npm run build` and output directory `dist`. No environment variables required.

## GitHub
Create a new repository named `RoomCraft-Frontend`. Upload the project files (not the enclosing folder or node_modules). Add your own screenshots and live demo URL after deployment.
