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
- **Strict Reset & Pocket Mode (changed 2026-12-10):** The default rule is strict — if the page goes hidden mid-block (app switch, tab switch, or screen lock), the block resets with no credit, because a web page cannot distinguish a locked phone from an app switch. **Pocket Mode** (Settings, defaults to **OFF**, opt-in) restores the survival behavior on the honor system: with Pocket Mode on, a running session survives the page being hidden. When a session starts, `activeSession` (`startedAt`, `durationMinutes`, `targetEndTime`) is saved inside `hasmada_timer_v1_state` and cleared on completion, deliberate reset, strict reset, or strict restore. On page load, a saved session is resumed or completed from `targetEndTime - Date.now()` (awarding points, adding the *sefer*, and showing any unlock celebration if the end time has passed) **only if Pocket Mode is on**; with Pocket Mode off, a saved session found on load is voided — the app was closed mid-block, so the block does not count. During a block the app holds a screen wake lock so the screen does not time out mid-block, re-acquiring it a bounded number of times if the OS releases it while the page is still visible.
- **Pre-Session DND Gate:** Transient modal reminding users to enable Do Not Disturb (with an iOS Control Center / Android Quick Settings quick-swipe tip, **"I've Enabled DND — Begin"** button, and **"Don't show again"** preference).
- **Backup & Restore (added 2026-12-23, after David's phone cleared the app's stored data at ~22 sefarim):** All progress lives only in localStorage on the device — no account, no cloud copy. Settings → **Backup & Restore**: **Export backup** downloads one small JSON file (`hasmada-timer-backup.json`: `{app, kind, version, exportedAt, state:{preferences, sessions}}`); **Import backup** offers a file picker, validates/sanitizes every session, asks for confirmation naming both shelf sizes, then fully replaces the current state (new-phone case; no merge). A web app cannot silently write or overwrite a file on the phone, so backup is manual one-tap by platform necessity; a dismissible home banner reminds the user when they have sessions and the last backup is missing or ≥7 days old (dismiss snoozes 3 days; `lastBackupAt`/`backupSnoozedUntil` live in preferences). On load the app also requests `navigator.storage.persist()` so the browser exempts its data from automatic eviction under storage pressure, and Settings shows the protection status; this does not protect against manually clearing site data or uninstalling — the backup file covers that.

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
- **Completion Alerts & Lock-Screen Presence:**
  - **Double Soft Chime (Default ON):** `softChimeEnabled` defaults to `true`. On completion (or Test), the Web Audio API plays the two-note 432Hz/540Hz bell cycle **twice** (~0.7s pause between cycles, under ~5s total) at the selected **Low / Medium / High** volume. If `AudioContext` is suspended when returning from a locked screen, the chime automatically plays on the user's first tap instead of being dropped.
  - **Completion & Lock-Screen Notifications (Default ON):** **Notify me when a block finishes** (`notificationsEnabled: true`) uses the standard Notification API (`ServiceWorkerRegistration.showNotification` with `new Notification` fallback), requesting permission only when starting a session (never on page load; silent if denied). While running, a silent tagged notification (`Learning b'retzifus — until [end time]`) is shown once without per-second updates; on completion (including on return if time elapsed while locked), it is replaced with `Block complete — +[X] pts, new sefer added` (with default OS sound and vibration); on early reset/abort, it is dismissed.
  - **Vibration:** Tactile pulse (`navigator.vibrate([250, 120, 250, 120, 350])`) fires on completion.
  - **Platform Limits:** Uses zero silent-audio loops, media-session hacks, or fake lock-screen countdowns, and does not wake or turn on a locked screen (which web apps cannot do). Screen Wake Lock remains the primary mechanism for keeping the display awake during a session.
- **Per-Session Delete (added by Muse, Dec 5):** Each row in Recent Sessions has a small × button; after a confirmation, that single session is removed from `state.sessions` and everything derived (points, minutes, sefarim/shelf, ranks, finishes, milestones, streaks, all lookback totals) is recalculated from the remaining sessions, since all stats are computed from the session list. Storage key and format unchanged.
- **Local Persistence:** Stored in `localStorage` (`hasmada_timer_v1_state`) with automatic in-memory fallback banner if storage is restricted.
