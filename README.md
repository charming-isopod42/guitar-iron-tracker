# Guitar & Musculation Tracker

A lightweight, local-first, gamified progress tracker designed for **GitHub Pages** static hosting. It tracks rhythm guitar practice (with a punk-rock / staccato metronome focus) and bodyweight home musculation (with a 12-week wall handstand push-up progression), using `localStorage` for persistence and separate JSON files for cross-device backups.

## Features

- **Overview Tab**
  - **Gamification & XP**: Overall level, XP progress bar, and separate XP totals for Guitar and Musculation (`500 XP` per level).
  - **Stats**: Active streak, last-7-days guitar minutes, and last-7-days musculation tonnage.
  - **16-Week Activity Heatmap**: Visualizes days with Guitar, Musculation, or both.
  - **Monthly Calendar & Day Inspector**: Shows upcoming (**To Come**) sessions in amber/emerald and completed (**Done**) entries in sky blue. Clicking a day displays its details and lets you mark planned items done.
  - **Upcoming Queue**: Quick preview of the next planned sessions.
- **Plan Tab**
  - Add, delete, and group planned sessions into **Overdue**, **Today**, and **Upcoming**.
  - **Confirm Done & Claim XP** modal logs the completed session into Guitar or Musculation history and awards XP.
- **Guitar Tab**
  - **Metronome**: Web Audio API click track (40–240 BPM), visual 4-beat indicator, live `MM:SS` elapsed timer, and **Use BPM** helper.
  - **Metronome Sessions Log**: Persists start timestamp, duration, and BPM in `localStorage` (`gm_metro_usage_v1`) with a one-click **Use** button to prefill the practice form.
  - **Practice History**: Log songs/exercises, BPM, minutes, XP rewards, and notes.
- **Musculation Tab**
  - **HSPU Form Guide**: Built-in cues for floor/elevated pike push-ups, clean/diamond push-ups, hollow body holds, plank shoulder taps, chest-to-wall holds, wall HSPU negatives, and grip force trainer finishers.
  - **Workout Logger & PR Board**: Live Epley estimated 1RM and volume preview, split filtering, and personal records table.
- **Separate JSON Sync**
  - Import and export `guitar-data.json` and `musculation-data.json` independently via **Sync / Import JSON**.

## Deploying to GitHub Pages

1. Place the tracker HTML file in the root of your repository as `index.html`.
2. Commit and push to your default branch:
   ```bash
   git add index.html README.md
   git commit -m "Add tracker and README"
   git push
   ```
3. In your GitHub repository settings under **Pages**, serve from your branch root (`/ (root)`).

## Data & Privacy

- All logs, plans, and metronome session timestamps stay in browser `localStorage` (`gm_tracker_data_v2` and `gm_metro_usage_v1`).
- Keep the public repository free of personal JSON backups; export and transfer your JSON files manually between devices or private storage.
