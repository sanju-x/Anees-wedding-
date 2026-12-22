# Abdulla Mohammed P & Lisna C — Wedding Invitation

Interactive single-page Muslim wedding invitation (Burgundy, Ivory & Champagne Gold theme) for **Abdulla Mohammed P & Lisna C** (Wednesday, 23 December 2026 — Royal Plaza Auditorium, Pappadan, Pandallur).

## Included Files
- `index.html` — Complete self-contained wedding invitation website (interactive A & L burgundy wax-seal envelope, floral chandelier hero, live countdown, Google Maps embed & directions, `.ics` calendar download, wedding schedule, family blessings, and light Web Audio background music).
- `cover.png` — Minimal 16:9 burgundy cover card (also linked as the WhatsApp/Open Graph link preview image).
- `.nojekyll` — Ensures clean static hosting on GitHub Pages.

## How to Publish on GitHub Pages
1. Extract this `.zip` file.
2. Create a new **Public** repository on GitHub (e.g., `abdulla-lisna-wedding`).
3. Click **uploading an existing file**, drag and drop `index.html`, `cover.png`, `.nojekyll`, and `README.md` directly into the root, and click **Commit changes**.
4. Go to **Settings** -> **Pages**, set **Branch** to `main` and folder to `/ (root)`, then click **Save**.
5. Wait 1–2 minutes and refresh the **Pages** page to copy your live `https://<username>.github.io/<repo-name>/` link.

## Alternative: Netlify Drop (30 Seconds)
1. Extract this `.zip` file into a folder.
2. Go to `https://app.netlify.com/drop` and drag the extracted folder directly into the upload box.

## Optional: Use Your Own MP3 Music
1. Add your audio file as `music.mp3` in the same folder as `index.html`.
2. Open `index.html` and uncomment the `<audio id="customMusic" src="music.mp3" loop preload="auto"></audio>` line near the top of `<body>`.
