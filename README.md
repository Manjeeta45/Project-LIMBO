# LIMBO — A Living Particle Universe

LIMBO is a browser-based interactive generative-art experience built with Three.js. Switch between particle worlds, change density/glow/speed, interact with the universe using your cursor, or enable optional webcam hand tracking.

## Requirements
- Node.js 18+ (Node.js 20 LTS recommended)
- VS Code
- Modern browser with WebGL
- Webcam is optional; camera access requires `localhost` or HTTPS

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Controls
- Move the cursor to push nearby particles.
- Select Cosmic Eye, Galaxy, Bloom, Portal, or Vortex.
- Adjust particle density, glow intensity, and animation speed.
- Randomize to switch worlds and palette.
- Enable hand tracking to use the webcam. Grant permission when prompted.

## Tech
- Three.js — WebGL particle rendering
- MediaPipe Tasks Vision — browser hand landmark detection
- Vite — development server and production build
- Vanilla JavaScript and CSS

## Notes
Hand tracking downloads the MediaPipe model and WASM runtime from their official hosting URLs on first use, so internet access is required for that feature. Mouse interaction works without camera access. Performance depends on the device's GPU; lower particle density on slower machines.

## Resume description
**LIMBO — Interactive Generative Particle Universe**  
Built a real-time 3D generative-art experience using Three.js and WebGL, with five procedural particle formations, interactive cursor-based particle forces, live visual controls, and optional webcam hand tracking using MediaPipe. Added responsive UI, performance-aware particle controls, and a production build workflow.


## Run without Node.js (browser/CDN version)

1. Open this folder in VS Code.
2. Install the VS Code extension **Live Server** (Ritwick Dey).
3. Right-click `index.html` and choose **Open with Live Server**.
4. Keep an internet connection so the browser can load Three.js and MediaPipe from jsDelivr.

This version uses CDN imports and does not require `npm install` or `npm run dev`. If the Live Server extension is unavailable, use a browser-based IDE that supports Vite/npm projects.
