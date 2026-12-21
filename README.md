# Essential Restaurant — HTML, CSS and JavaScript

A static, responsive restaurant ordering demo. No React, TypeScript, npm, bundler or build command is required.

## Run locally
Open `index.html` in a browser. For service-worker/PWA testing, serve this folder over localhost or HTTPS.

## Deploy to Vercel
Import the GitHub repository. In Project Settings → Build and Deployment:
- Framework Preset: Other
- Root Directory: `./`
- Build Command: leave empty (or disable override)
- Output Directory: leave empty (or `.` if Vercel requires a value)
- Install Command: leave empty

Ensure `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js`, and `assets/` are directly in the repository root.

## Demo limitations
- Product prices and imagery are illustrative placeholders.
- Cart data is stored in the browser's localStorage.
- Checkout only displays a local demo summary. It does not transmit orders, take payment, or arrange delivery.
- Delivery fee, address, contact details and delivery zones have not been invented.
- Product photos and web fonts load from external services when internet is available.

## Main files
- `index.html`: page structure and dialogs
- `styles.css`: responsive visual system and animation
- `app.js`: product data, search, categories, cart and demo checkout
- `manifest.webmanifest` and `sw.js`: basic PWA setup
