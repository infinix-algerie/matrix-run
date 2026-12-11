# Infinix NOTE 60 Pro — Matrix Run

Mobile-first Active Matrix dot-display platformer campaign web app for Algeria.

## 1. Where the API address goes
Open `src/config.ts` and update `API_URL` if you ever deploy a new Google Apps Script web app URL:

```ts
export const API_URL = 'https://script.google.com/.../exec';
```

The game includes a built-in 4-channel 8-bit Web Audio chiptune synthesizer (`src/engine/chiptune.ts`) with separate Music & Sound FX toggles in Settings. The current level pack is `LEVEL_VERSION = '6'` (`src/engine/levels_v6/`), while v1 levels and replay remain preserved in `src/engine/v1/`.

### Replacing the JBL Chaâbi music track
Upload your MP3 to public/assets/audio/ named jbl-music.mp3 (replace the old one).

## 2. How to test the game without registering
Open `#/play?test=1&fps=1` in your browser. This unlocks a **Stage Select (1–5)** bar, an **Invincible** toggle, a live **FPS** meter, and the exact **Max score/stage** readout so you can test all 5 stages and the Stage 5 boss without saving scores.

## 3. How to open the Admin page
The admin dashboard is hidden from public navigation. Open `#/admin` directly in your browser address bar, then enter your admin key (stored in `sessionStorage` for your current tab only).

## 4. How to export winners every Monday
The weekly leaderboard resets every **Monday at 00:00 Algeria time**.
1. Open `#/admin` and enter your admin key.
2. Select the completed week from the dropdown (for example, `w51: 23 to 29 Nov 2026`).
3. Click **Verify** next to each top-5 winner and Stage 5 Club finalist to re-run their input log deterministically in the browser and confirm `Verified`.
4. Click **Export CSV** to download the full Top 50 and Stage 5 Club table (including full phone numbers, player codes, and SMS opt-in status).
