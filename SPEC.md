# Hasmada Timer — V1 Product Spec & Implementation Summary (Latest Iteration)

Universal Pomodoro-Style *B'retzifus* Engine for Torah Learning

## 1. Overview & Core Principles
- **Universal:** Neutral and unopinionated—works for any *sefer*, *masechta*, or Torah study topic.
- **Strict Focus (*B'retzifus*):** Rewards completely uninterrupted blocks of learning with zero partial credit on early exit or tab/app switch.
- **Shabbos-Compatible:** Supports honor-system retroactive logging for Shabbos, Yom Tov, and phone-free *sedarim* up to 7 days back.
- **Calm & Distraction-Free:** Understated Beis Midrash aesthetic with Day and Night themes, Ashkenazi pronunciation (*Masmid*, *Shabbos*), and zero social feeds or leaderboards.

## 2. Timer & Focus Engine
- **Presets & Custom Input:** Quick-select presets (**5m**, **10m**, **15m**, **30m**) plus validated whole-minute custom input (**1–180 minutes**).
- **Drift-Free Countdown:** Uses `targetEndTime - Date.now()` delta comparison rather than tick counting.
- **Screen Wake Lock API (`navigator.wakeLock`):** Requests `'screen'` wake lock when a live session starts, with graceful fallback status and automatic re-acquisition on return.
- **Strict `visibilitychange` Reset:** Immediately aborts the timer with zero partial credit if `document.visibilityState === 'hidden'`—with an optional **Allow Screen Auto-Lock** toggle in Settings for users whose phones turn off the screen due to Battery Saver.
- **Pre-Session DND Gate:** Transient modal reminding users to enable Do Not Disturb (with an iOS Control Center / Android Quick Settings quick-swipe tip, **"I've Enabled DND — Begin"** button, and **"Don't show again"** preference).

## 3. Offline / Shabbos Logging
- **+ Log Offline / Shabbos Session:** Modal allowing selection of any date within the past **7 days** and any duration (**1–180 minutes**, with 5/10/15/30m quick buttons).
- Records `source: 'offline_log'`, displays a subtle gold indicator dot on the *sefer* spine, awards full points, updates weekly/30-day/6-month/12-month totals, celebrates any newly unlocked rewards, and retroactively heals streaks.

## 4. Gamification, Rewards & Virtual Bookshelf
- **Points Engine:** `1 pt/min` base + **+5 pts** (15–29 min) or **+15 pts** (30+ min).
- **Prominent *B'retzifus* Time & *Masmid* Rank Ladder:** Lead stat card displays total uninterrupted time (`Xh Ym` + total minutes) and rank progression:
  - *Starter* (`0–59m`) → *Shakedan* (`1h+`) → *Masmid* (`5h+`) → *Masmid Gadol* (`15h+`) → *Ba'al Hasmada* (`40h+`) → *Ba'al Hasmada II* (`100h+`) → *Ba'al Hasmada III* (`250h+`).
- **Day Streak:** Consecutive local calendar days with >= 1 completed session (live or offline), with retroactive healing and preserved **Best** high-water mark.
- **Virtual Bookshelf:**
  - Displays 1 *sefer* spine per completed block, **10 *sefarim* per row**, capped at **3 visible shelves** with internal vertical scrolling.
  - **Upcoming Milestone Roadmap & Always-Visible "Next Reward" Lines:** Progress bar and tier pills (**10, 25, 50, 75, 100**, then every **50**) plus 3 always-visible lines directly below the bar showing **Next rank**, **Next milestone**, and **Next shelf finish** (or `✓ Complete` when maxed).
  - **Unlockable Shelf Finishes (via Points):** *Warm Birch* (0 pts), *Beis Midrash Oak* (100 pts), *Walnut & Brass* (500 pts), *Yerushalmi Stone* (1,500 pts).
  - **Gold-Foil Spines:** *Sefarim* earned after 25 blocks gain gold-foil spine bands.
  - **Ranks & Rewards Modal:** Prominent **Ranks & Rewards** button opens a modal grouped into **Ranks**, **Milestones / Keepsakes**, and **Shelf Finishes**, each showing `Earned ✓` or `Locked` with exact remaining requirements.
  - **Unlock Celebration on Completion:** Compares before/after totals on every live or offline session completion; when any new rank, milestone, gold-foil spine tier, or shelf finish is unlocked, displays an explicit **Session Complete** celebration modal listing each unlock.
- **Block Breakdown & Longer Lookback Totals:** Toggleable **This Week (Sun–Shabbos)** and **Past 30 Days** breakdown across `5m`, `10m`, `15m`, `30m`, and `Custom` buckets, plus rolling **Last 6 Months** and **Last 12 Months** totals showing *B'retzifus* time and block count.

## 5. Aesthetics, Audio & Persistence
- **Day Mode:** High-separation warm parchment (`#E2D9C8`), near-white cards (`#FDFBF7`), elevated surfaces (`#EFE8DA`), crisp borders (`#C6B7A0`), and leather-bronze (`#7D5E38`), slate-navy (`#2B4162`), and sage (`#2E5E4E`) accents.
- **Night Mode:** Deep sapphire/slate (`#0F172A`) with lifted cards (`#243247` / `#2E3E57`), clear borders (`#475569`), readable muted text (`#B0C0D4`), and warm dark-wood (`#6E4F32` / `#4A331F`) + brass (`#C9A45C`) accents.
- **Completion Alerts:** Tactile vibration (`navigator.vibrate([250, 120, 250, 120, 350])`) and toggleable Web Audio API 432Hz two-note bell chime with **Low / Medium / High** volume selector and **Test** button.
- **Local Persistence:** Stored in `localStorage` (`hasmada_timer_v1_state`) with automatic in-memory fallback banner if storage is restricted.
