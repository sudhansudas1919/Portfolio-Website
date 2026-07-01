# AGENTS.md

## Cursor Cloud specific instructions

This repository is a fully static portfolio website (`index.html`, `css/style.css`, `js/main.js`). There is **no build step, no package manager, no dependencies, and no automated tests or linters**.

### Running the site
Serve the static files from the repo root and open in a browser:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`. Any static file server works (`npx serve .` is an alternative). Editing HTML/CSS/JS requires only a browser refresh — there is no hot reload or watcher.

### Testing
There is no test/lint/build tooling. Verify changes manually in the browser. Core interactive features to exercise: theme toggle (header sun/moon icon), project category filters (Projects section), the typed hero text, scroll-reveal animations, and the contact form (submitting shows a client-side success message; nothing is sent to a backend).
