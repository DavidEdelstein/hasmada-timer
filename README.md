# Hasmada Timer — B'retzifus Torah Focus

A strict, offline focus timer for uninterrupted Torah learning. Pick a block of time, put the phone down, and learn *b'retzifus* — without interruption. A block only counts if you finish it: leave the app mid-session and it resets, with zero partial credit.

No accounts, no sign-ups, no server. Your progress lives only on your own device.

**Use it here:** https://davidedelstein.github.io/hasmada-timer/

## Install it on your phone (30 seconds)

- **Android (Chrome):** open the link, tap the browser menu (⋮), then **Add to Home screen** / **Install app**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

It then opens full-screen like a regular app and works completely offline.

## How it works

- **Presets:** 5, 10, 15, or 30 minutes, or set a custom time (1–180 minutes).
- **Strict rule:** switching tabs or apps during a session resets it — no partial credit. That's the point: one block, fully focused.
- **Shabbos / offline learning:** learned without your phone? Use **Log Offline / Shabbos Session** afterwards (up to 7 days back) — it counts fully and can heal a broken streak.
- **Points:** 1 point per minute, plus a block bonus (+5 at 15 minutes, +15 at 30 minutes).

## Rewards — your growing library

- **1 completed block = 1 sefer** on your virtual bookshelf. Sefarim from your 25th block onward get gold-foil bands.
- **Ranks** (by total B'retzifus time): Starter → Shakedan (1h+) → Masmid (5h+) → Masmid Gadol (15h+) → Ba'al Hasmada (40h+) → Ba'al Hasmada II (100h+) → Ba'al Hasmada III (250h+).
- **Shelf finishes** (unlocked with points): Warm Birch (0) → Beis Midrash Oak (100) → Walnut & Brass (500) → Yerushalmi Stone (1,500).
- **Milestones:** 10, 25, 50, 75, 100 sefarim, then every 50 — they never run out.
- Tap **Ranks & Rewards** in the app to see everything you've earned and exactly what the next unlock needs.
- **Look back:** the app totals your learning for this week, the past 30 days, the last 6 months, and the last 12 months.

## Privacy

Everything is stored in your browser's local storage on your device (`hasmada_timer_v1_state`). Nothing is sent anywhere. Clearing your browser data clears your progress.

## About this repo

- `index.html` — the whole app: one self-contained file, zero external dependencies, works offline.
- `manifest.webmanifest`, `sw.js`, `icons/` — the PWA wrapper that makes it installable.
- `SPEC.md` — the full design spec.
- `GUIDE.pdf` — a one-page printable quick-start guide.

Day and Night themes, Ashkenazi pronunciation (*Masmid*, *Shabbos*), no social feeds, no leaderboards — by design.

---

*Prepared by Yitzchak Edelstein — questions or feedback: yitzedelstein@gmail.com*
