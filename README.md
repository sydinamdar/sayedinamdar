# Sayed Inamdar — Personal Portfolio (GitHub Pages)

Static single-page portfolio website, built for GitHub Pages hosting.

---

## Quick Start (Local Preview)

You can preview the site locally without any build tools:

### Option A — Python HTTP server

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### Option B — Node static server

```bash
npx serve .
```

Then open <http://localhost:3000>.

---

## Deploy to GitHub Pages

1. Push these files to a GitHub repository.
2. Go to the repository **Settings > Pages**.
3. Under **Build and deployment**, select **Source: Deploy from a branch**.
4. Choose the `main` branch and the `/(root)` folder.
5. Click **Save**. The site will be live at `https://<your-username>.github.io/<repo-name>/`.

The `.nojekyll` file is included so GitHub Pages serves the assets as-is, without Jekyll processing.

---

## Customization

- Replace `YOUR_EMAIL@example.com` in the built JavaScript to make the contact form open your email client. The placeholder is currently in the minified bundle under `assets/`.
- Edit the source in a separate `frontend/` project if you want to make larger changes, then rebuild and replace the contents of this repository.

---

## Files

- `index.html` — main page
- `assets/` — bundled CSS and JavaScript
- `favicon.svg`, `si-favicon.svg`, `icons.svg` — icons
- `sayedinamdar.JPG` — profile photo
- `.nojekyll` — disables Jekyll processing on GitHub Pages
- `.gitignore` — keeps the repo clean

---

## License

Private — Sayed Inamdar. All rights reserved.
