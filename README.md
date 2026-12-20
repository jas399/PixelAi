# PixelAI App starter
Mobile-first installable Progressive Web App (PWA). It can be added to a phone home screen and opened in an app-like window.

## Included
- Video and image creation interface
- Prompt, aspect ratio, duration and quality controls
- Optional reference image upload
- PWA manifest, service worker and icon
- Node/Express backend endpoint placeholder

## Run locally
Requires Node.js 18+. Run `npm install`, then `npm start`, then open `http://localhost:3000`.

## Seedance-level quality: important
This ZIP is the app shell and backend foundation, NOT a trained AI model and NOT yet connected to Seedance. A real, authorized model API plus its provider-specific adapter must be implemented in `server.js`. Confirm current API availability, model/version support, input/output limits, pricing and usage rights with the provider before integration. Do not assume every Seedance version has a public API.

Keep API credentials in server-side environment secrets. Never put keys in `index.html`, `app.js`, or a public GitHub repository. The app deliberately reports that generation is not configured rather than displaying fake results.

## Publish/install
Deploy to a Node.js host with HTTPS, open the URL on your phone, then choose Install/Add to Home Screen. Native iOS/Android packaging can be a later step using the same backend.
