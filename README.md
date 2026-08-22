# PRJT MGR

PRJT MGR is a self-contained client and project task manager built with vanilla HTML, CSS, and JavaScript. It supports List and Kanban workflows, custom statuses, task details and subtasks, project notes, appearance and typography controls, and browser-local persistence.

## Demo data

The public release starts with one clearly labeled fictional sample project. Changes are stored only in the current browser and website origin through `localStorage`; they do not sync between devices or between localhost and a hosted copy.

## Run locally

No dependencies or build step are required.

```bash
python3 -m http.server 4173
```

Then open `http://127.0.0.1:4173/`.

## Publish with GitHub Pages

1. Push this repository to GitHub using the `main` branch.
2. Open **Settings → Pages** in the GitHub repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main`, choose `/(root)`, and save.
5. Open the Pages URL shown by GitHub after deployment completes.

Because the app has no build process, GitHub Pages can serve `index.html` directly from the repository root.

## Data and security

- Project data is stored in browser `localStorage` and is not encrypted.
- Do not store real passwords, recovery codes, financial information, or other sensitive credentials in the app.
- Clearing site data, using another browser, or changing domains creates a separate data store.
- The interface loads optional typefaces from Google Fonts.
- There is no backend, account system, analytics integration, or cross-device synchronization.

## Architecture

The complete application lives in `index.html`, including styles, JavaScript, starter data, migrations, persistence, version history, and UI markup. The single-file architecture is intentional.

## License

MIT © 2026 Zuous Studio. See [LICENSE](LICENSE).
