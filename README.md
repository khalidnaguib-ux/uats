# UATS assistant (concept demo)

A phone-style app demo of an AI website assistant, prepared by Khalid Naguib as a concept for United ATS. **Not the official United ATS website or app.**

- `index.html` – the app (GitHub Pages serves it).
- `worker.js` – the Cloudflare Worker that keeps the Gemini API key secret and answers chat messages.
- `kb.txt` – the website content the assistant answers from (snapshot of unitedats.com, 20 December 2026).

## Setup

1. Make this repository public (Settings → Change visibility).
2. Turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main`, folder `/`).
3. Create a free Gemini API key in Google AI Studio.
4. In Cloudflare, create a Worker, paste `worker.js`, and deploy.
5. In the Worker's Settings → Variables and Secrets add:
   - `GEMINI_API_KEY` (Secret): the key from step 3
   - `ALLOWED_ORIGIN` (Text): `https://khalidnaguib-ux.github.io`
6. Put the Worker's address in `WORKER_URL` at the top of the script in `index.html`.

The API key never goes in this repository.
