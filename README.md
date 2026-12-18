# Rep

A minimal, offline gym and nutrition log, in Persian with English exercise names.

**Rep** یه اپ ساده و آفلاین برای ثبت تمرین و تغذیه‌ست، به فارسی و با اسم انگلیسی حرکت‌ها.

## What's in it

- **Today**: the day's exercises. Each one has a figure with the working muscle in orange, side and front views with guide lines, set buttons, a weight field and a round set/rest timer.
- **Food**: meal photos and manual entries, with calorie and protein totals against a daily target.
  Photos taken offline wait in a queue on the phone. Once online, each one is sent to the
  Gemini API (free tier) for a calorie and protein estimate, and the result is saved on the phone.
- **Log**: the 14-day calibration grid, body-scan numbers and day history.
- **Words**: a small English gym glossary.

## Privacy: what goes on GitHub and what doesn't

This repo holds **only general app files** that could be shared with anyone:
code, exercise text and the illustrations in `img/`.

Everything personal stays **on the device** where the app is used:

| Data | Where it lives |
| --- | --- |
| Sets, weights, checklists, notes, body scans | the browser's `localStorage` on the phone |
| Meal photos | the browser's IndexedDB on the phone |
| Gemini API key | pasted once in the app (Food → settings), saved in the phone's `localStorage`, never in code |
| Other API keys (for scripts) | an environment variable or a local `.env`, never in code |
| Backups (History → Backup) | a `rep-backup-*.json` file you keep, e.g. in Files or iCloud Drive; it holds days, meals with photos and body scans, never the API key |
| Raw generated frames | a local folder such as `frames/`, ignored by git |

`.gitignore` blocks keys, `.env` files, personal data folders and photo formats
(`.jpg`, `.png`, `.heic` and so on). App illustrations are kept as `.webp` in `img/`
so they stay tracked. Before adding a new image, check that it is an illustration
and not a personal photo.

## Run it

It is a single static page. Any static host works.

- **On iPhone**: open the hosted page in Safari, tap Share, then Add to Home Screen.
  After the first visit the app opens without internet.
- **Locally**: `python3 -m http.server` in this folder, then open `http://localhost:8000`.

## Images

Exercise illustrations are black line art with a white fill, and the working muscle
in soft orange `#FF9A5C`. They are generated in Gemini (start and end of each move,
side and front). Only the squat (`img/squat-a.webp`, `img/squat-b.webp`) is done so far.
