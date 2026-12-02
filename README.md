# Toolbox

A lightweight, installable, phone-first PWA for small utilities. Each tool lives on its own page under `tools/<tool-id>/`, so it can be opened directly, bookmarked, installed to a phone home screen, and maintained independently.

## Add a new tool

1. Create a folder: `tools/my-tool/`.
2. Add `tools/my-tool/index.html`. Make it a complete, self-contained page (HTML, CSS, and JavaScript can live in that file).
3. Give the page a mobile viewport, accessible controls, and touch-friendly sizing. Prefer local browser APIs and local storage; avoid requiring a server or account.
4. Add a tool card to the `TOOLS` array in the root `index.html`. Use a relative URL such as `./tools/my-tool/`, a short name, a one-line description, and an emoji icon.
5. Test at a phone-sized viewport and on a real phone. Check touch input, keyboard behavior, orientation, and permissions.
6. Commit and push. GitHub Pages can serve the repository as a static site.

### Tool page conventions

- **One tool = one page.** Keep each tool in its own directory with its own `index.html`.
- Link back to the Toolbox home page with `../../` from a tool page.
- Use relative asset paths so GitHub Pages works beneath a repository path.
- Do not assume a root URL of `/`; use relative URLs.
- Keep data on-device by default. Explain clearly if a tool sends data elsewhere.
- Support portrait phone layouts first, then expand for tablets and desktops.
- For large files, make export/download actions explicit and never silently upload user content.

## Run and publish

This is a static PWA; no build step or backend is required.

- Local preview: serve the repository folder with any static HTTP server (for example, `python3 -m http.server 8000`) and open it in a browser. Service workers and install prompts require localhost or HTTPS.
- GitHub Pages: in **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The site will be published at `https://<username>.github.io/toolbox/`.
- Open that URL on your phone. Use the browser menu's **Add to Home screen** / **Install app** action.
- The service worker caches the shell and tool pages after the first successful visit. Reload after deployment if you need to force an update.

## Current tools

- **Audio Studio** — record/import audio, arrange and layer clips, trim/split, apply effects, and export an MP3.

## Audio Studio notes

Audio capture requires microphone permission and a secure context (HTTPS or localhost). MP3 export uses the LAME encoder loaded from jsDelivr; if the encoder cannot be reached, export falls back to WAV. Browser audio capabilities vary by device. Keep the page open while rendering/exporting longer projects.
