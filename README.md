# FlowPilot — AI Smart Productivity 2.0

A lightweight, responsive productivity workspace built with plain HTML, CSS and JavaScript. No framework, build step, database, or paid hosting is required.

## Features
- Create, complete, delete, search and filter tasks with priority levels.
- 25-minute Pomodoro focus timer.
- Task completion and focus-minute statistics.
- AI daily planner with offline demo mode and optional OpenRouter integration.
- Responsive dark interface for phones, tablets and desktops.
- Tasks are saved in the current browser using localStorage.

## Run locally
Open `index.html` in a modern browser. No installation is needed.

## Publish with GitHub Pages
1. Upload `index.html`, `README.md`, `CHANGELOG.md`, and `LICENSE` to the repository's `main` branch.
2. Open repository **Settings → Pages**.
3. Select **Deploy from a branch**, choose **main** and **/(root)**, then press **Save**.
4. Wait for deployment. GitHub will show the Pages URL in the Pages settings.

## Enable live AI (optional)
1. Create an account and API key at https://openrouter.ai/.
2. In FlowPilot, press **AI Settings**.
3. Paste your own key and keep model ID `openrouter/free`.
4. Save, then press **Generate my plan**.

Free model availability and rate limits can vary. The app remains usable in offline demo mode without an API key.

## Security
- Never commit an API key to this repository, source code, README or screenshots.
- This prototype stores the key in the current browser's localStorage and sends requests directly from that browser to OpenRouter. The key is not uploaded to GitHub.
- Do not save a personal key on a shared device. Anyone with access to the same browser profile may be able to inspect or use it.
- A public production app should route AI calls through a secure backend/serverless function, with authentication, rate limits and server-side secrets.
- Tasks are stored locally. Clearing browser site data removes them. There is no account system or cloud sync in this version.

## Files
- `index.html` — complete application
- `README.md` — project documentation
- `CHANGELOG.md` — version history
- `LICENSE` — MIT license

## Roadmap
- [ ] Secure server-side AI proxy
- [ ] Calendar and recurring tasks
- [ ] Export/import tasks
- [ ] Multi-language interface
- [ ] Optional cloud sync and accounts

## License
MIT. See `LICENSE`.
