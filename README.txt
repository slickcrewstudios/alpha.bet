# Edge Tracker — Setup Instructions

## How to Install as an App on Your Phone or Computer

### Option 1: Host for Free on GitHub Pages (Recommended)

1. Go to github.com and create a free account
2. Create a new repository called `edge-tracker`
3. Upload all files from this zip (index.html, manifest.json, sw.js, icons/)
4. Go to Settings → Pages → set Source to "main branch"
5. Your app will be live at: https://yourusername.github.io/edge-tracker

Then on your phone:
- **iPhone (Safari):** Open the URL → tap Share → "Add to Home Screen"
- **Android (Chrome):** Open the URL → tap the install banner or menu → "Add to Home Screen"

On your computer:
- **Chrome/Edge:** Open the URL → click the install icon in the address bar

---

### Option 2: Run Locally (No hosting needed, computer only)

1. Unzip the files into a folder
2. Install Node.js from nodejs.org (free)
3. Open Terminal / Command Prompt in that folder
4. Run: `npx serve .`
5. Open `http://localhost:3000` in Chrome or Edge
6. Click the install icon in the address bar to install as an app

---

### Your Data
All bets are saved locally on your device using localStorage.
They persist between sessions automatically — no account needed.

---

### Files in this package
- `index.html` — The full app
- `manifest.json` — PWA configuration
- `sw.js` — Service worker (enables offline use)
- `icons/` — App icons
- `README.txt` — This file
