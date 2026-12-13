# Way of the Wind

Web-based game extracted and structured for GitHub / GitHub Pages.

## Structure
- `index.html` — Main game entry point with all asset references linked to `assets/`
- `assets/` — Extracted images, sprites, backgrounds, and audio files (686 files)
- `manifest.json` — Original placeholder-to-asset mapping

## Running Locally
Because browsers restrict some media and fetch operations over `file://`, serve the folder over HTTP:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
