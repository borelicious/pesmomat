# Pesmomat

A Songless-style song-guessing game for domestic (Grand Production, 2000s) music.
Single self-contained static page — no build step, no server, no dependencies to install.

Audio uses free, keyless previews from Apple (iTunes Search) and Deezer, played from 0:00.
Scores and stats are stored per-browser in `localStorage`.

## Files

- `index.html` — the whole game. This is the only file that has to be served.
- `.nojekyll` — tells GitHub Pages to serve files as-is (skip Jekyll processing).
- `README.md` — this file (optional; not served to players).

## Deploy on GitHub Pages (web UI — no git needed)

1. Create a GitHub account and sign in.
2. Click **New repository**. Name it (e.g. `pesmomat`), set it **Public**, and create it.
3. On the repo page choose **Add file → Upload files**, then drag in `index.html`
   and `.nojekyll`. Click **Commit changes**.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source: Deploy from a branch**,
   **Branch: `main`**, **Folder: `/ (root)`**, then **Save**.
6. Wait ~1 minute, then reload the Pages settings screen. It shows the live URL:
   `https://<your-username>.github.io/pesmomat/`
7. Open that URL, press play, and confirm the real audio works.

## Deploy on GitHub Pages (git command line — optional)

```bash
git init
git add index.html .nojekyll
git commit -m "Pesmomat"
git branch -M main
git remote add origin https://github.com/<your-username>/pesmomat.git
git push -u origin main
```

Then do steps 4–7 above.

## Notes

- GitHub Pages serves over **https** automatically, which the audio previews require.
- The published file is **read-only to the public** — visitors can only load it,
  not change or delete it. Only your GitHub account can edit the repo, so enable
  **two-factor authentication** on GitHub.
- Editing songs later: open `index.html`, find the `const SONGS = [` list near the top
  of the `<script>`, edit it, and re-upload / re-commit.
- The leaderboard is per-browser (each visitor sees only their own scores). A shared,
  global leaderboard would require a backend (e.g. Supabase).
