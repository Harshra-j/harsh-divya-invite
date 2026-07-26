# Harsh & Divya — Sangeet & Engagement

A single-page digital invitation for Harsh & Divya's Sangeet & Engagement celebration.

- **Date:** Sunday, 16th August 2026
- **Venue:** L'Elegant Hotel & Banquets (Ace Manor), 1/5, Maharajpur, Sahibabad Industrial Area Site 4, Sahibabad, Ghaziabad, Uttar Pradesh 201010

The page is a single self-contained `index.html` file — no build step, no dependencies to install.

## How to publish this for free with GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `harsh-divya-invite`).
2. Upload `index.html` (and this `README.md`) to the repository — either by dragging the file into the GitHub web UI ("Add file → Upload files") or via git:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Wedding invitation"
   git branch -M main
   git remote add origin https://github.com/<your-username>/harsh-divya-invite.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, choose branch `main` and folder `/ (root)`, then click **Save**.
5. GitHub will publish the site at:
   ```
   https://<your-username>.github.io/harsh-divya-invite/
   ```
   It can take a minute or two to go live the first time.
6. Share that link with everyone — it works on any phone or computer, no app needed.

## Editing later

Everything (names, date, event, venue, colors) lives in the one `index.html` file, so any small change can be made by opening it in a text editor.
