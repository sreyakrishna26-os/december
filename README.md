# Winter Whispers 2026 — Infonix Solutions

This is the original single-file website separated into maintainable files without redesigning its HTML, CSS, JavaScript, calendar content, or front-end interactions.

## Folder structure

```text
Winter_Whispers_Static/
├── index.html
├── netlify.toml
├── vercel.json
├── README.md
└── assets/
    ├── css/
    │   └── styles.css
    ├── js/
    │   └── script.js
    └── images/
        ├── image-01.jpg
        └── ...
```

## Run locally

Open `index.html` in a browser, or use VS Code Live Server. For a local HTTP server with Python:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy on Netlify

1. Push the contents of this folder to a GitHub repository, or drag this folder into Netlify's manual deploy area.
2. Set **Base directory** to `/` (or leave it blank).
3. Set **Build command** to blank.
4. Set **Publish directory** to `.`.
5. Deploy.

## Deploy on Vercel

1. Import the GitHub repository in Vercel.
2. Choose **Other** as the framework preset.
3. Leave the build command blank.
4. Set the output directory to `.`.
5. Deploy.

## Important: existing upload/database integration

The original page contains integration calls to `window.claude` (`claude.use('user')`, `claude.use('db')`, and `claude.use('assets')`) for administrator access, database content, and media uploads. Those are platform-specific APIs, not standard browser APIs, and Netlify/Vercel do not provide them automatically.

The files have been separated without replacing that integration or inventing a new backend. Therefore, the static page and its front-end presentation can be hosted, but the original database-backed upload/admin features require a compatible backend and authentication/storage service to be connected before they can work on Netlify/Vercel. The page's own fallback message is retained when that platform API is unavailable.

## External resources

The page loads Google Fonts and GSAP libraries from their public CDNs, so an internet connection is needed for those resources.
