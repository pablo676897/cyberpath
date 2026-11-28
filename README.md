# CyberPath

Duolingo-style app for learning the CSDP4VO *Cybersecurity & Data Protection* course: 16 units, 44 lessons, 286 questions (incl. Physical Security, Risk Management and exam prep), XP, streaks, hearts and mistake review. Installable as a PWA and works offline.

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `cyberpath`).
2. Upload all files from this folder (keep the `icons` folder).
3. Go to **Settings → Pages**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the app is live at `https://<your-username>.github.io/cyberpath/`.

## Install on your phone

- **Android (Chrome):** open the link → menu ⋮ → *Install app*.
- **iPhone (Safari):** open the link → Share → *Add to Home Screen*.

## Notes

- Progress is saved in the browser on each device (localStorage), so phone and PC keep separate progress.
- After changing files, bump `CACHE` in `sw.js` (e.g. `cyberpath-v2`) so installed apps pick up the update.
