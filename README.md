<<<<<<< HEAD
# Habit Tracker Desktop App

A sleek dark-mode desktop habit tracker built with Python & Tkinter, featuring weighted habits, periodic/weekly schedules, interactive progress & mood graphs, a notes workspace, and a startup motivational quote splash.

---

## Features

- **3 Pages (`Good Habits`, `Bad Habits`, `Notes`)**:
  - Switch via top tabs, **`Alt + Left` / `Alt + Right`**, or **gaming mouse Back / Forward thumb buttons** (circular navigation).
- **Weighted Priorities (Right-Click any habit)**:
  - **Important (`2×` weight)** — subtle dark-red row tint; counts double in `% done`, sidebar stats, and the daily progress chart.
  - **Normal (`1×` weight)** — default weight.
- **Flexible Schedules (Right-Click → `Set Schedule…`)**:
  - **Daily** (default), **Periodic** (every *N* days from a start day, `P` badge), or **Weekly** (select weekdays, `W` badge).
  - Unscheduled days show `—` and are excluded from that day's completion percentage.
- **Section Dividers (`YELLO`)**:
  - Click **`+ Add`** and type `YELLO` to insert a thin horizontal separator bar (e.g., to split Morning / Afternoon / Night routines). Drag it anywhere in the sidebar list.
- **Past-Day Protection**:
  - Previous days are locked by default against accidental clicks. Toggle **`🔒 Past: Locked`** in the sidebar or the bottom switch to edit past days/moods.
- **Monthly `TOTAL` Pill Colors**:
  - **Good Habits**: `< 34%` Red · `34–69%` Orange · `≥ 70%` Green
  - **Bad Habits**: `< 20%` Green · `20–49%` Orange · `≥ 50%` Red
- **Startup Quote Splash**:
  - Displays a random quote from `Hard Quotes.txt` with smooth fade-in and double-click fade-out. Add your own quotes on new lines (no numbering required).

---

## Running the App

### Option 1: Standalone Windows Executable
Open `App Version/Habit Tracker.exe` directly (no Python installation required).

### Option 2: Run from Python Source
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Double-click `Run Habit Tracker.bat` or run:
   ```bash
   python habit_tracker.py
   ```

All progress, habits, schedules, weights, moods, and notes are saved automatically to `habit_data.json`.
=======
# Habit_tracker_General_template
habbit tracker, with multiple functionalities
>>>>>>> 4d17d771e87b303cb1fe8f8e7f8a59d37eebd408
