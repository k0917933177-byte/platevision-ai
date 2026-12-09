# PlateVision AI

Multi-engine automatic license plate recognition (ALPR) web app — a single static page.

**Live site:** https://k0917933177-byte.github.io/platevision-ai/

## Features

- Upload a vehicle photo, take one with the camera, or try the built-in sample vehicles
- **Demo Mode** — offline simulation, works with no backend
- **Backend Config** — connect a recognition engine:
  - Google Colab endpoint (via Cloudflare Tunnel / ngrok; use the **Colab API Script** button)
  - Local model server (e.g. `http://localhost:8000/predict`)
  - OpenAI-compatible vision APIs (OpenAI, OpenRouter, LM Studio, Ollama)
- Detection results with confidence, bounding box and latency
- Scan history with CSV export

Auto-connect a Colab backend by opening:
`https://k0917933177-byte.github.io/platevision-ai/?colab=<your-tunnel-url>`

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8080
```

## Deploy

Hosted on GitHub Pages from the `main` branch (root folder). Every push to `main` redeploys the site.
