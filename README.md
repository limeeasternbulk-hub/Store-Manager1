# GitHub Program (UI/UX Preserved)

This repo is a ready-to-publish template for your existing program **without changing its UI/UX**.
Just paste your current HTML/CSS/JS into the marked sections and deploy via GitHub Pages.

## How to use

1. **Create a new GitHub repository** (public or private).
2. Download this folder as a ZIP, unzip it, and **drag-drop all files** into your repo.
3. Open `index.html` and **paste your existing HTML** between the `START/END: YOUR ORIGINAL UI` markers.
   - Keep your original `<link>` and `<script>` tags (CDNs, libraries) as they are.
   - If you already have separate `styles.css` or `script.js`, replace the placeholder files with your real ones.
4. **Commit and push**.

## Deploy on GitHub Pages (2 options)

### Option A: GitHub Pages with Actions (recommended)
- The included workflow `.github/workflows/pages.yml` will build and deploy automatically.
- Go to **Settings → Pages**, set **Source = GitHub Actions**. That’s it.

### Option B: Branch deployment (no Actions)
1. Go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select your **default branch** and **root** folder. Save.
4. Wait for the site to go live; you’ll get a Pages URL like `https://<your-username>.github.io/<repo-name>/`.

## Notes
- The `.nojekyll` file disables Jekyll so your assets load as-is.
- To preserve UI/UX exactly, do **not** change your existing libraries, HTML structure, or CSS.
- If your original program is a single HTML file, you can simply paste it into `index.html` and keep only what you need.

## Local preview (optional)
Open `index.html` directly in your browser, or use a simple HTTP server:
```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000
```
