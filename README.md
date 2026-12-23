# Polyhistoria lessons

New lessons for the Polyhistoria iPhone app. The app checks the `lessons/` folder here and downloads any new or changed file, so lessons arrive without an Xcode rebuild.

- One JSON file per subject per week, named `YYYY-MM-DD-subject.json` (the Monday of the drop week).
- Same format as the lessons bundled in the app. Lesson ids must be unique everywhere.
- A scheduled task adds a new drop every week. Every file is checked with the app repo's `scripts/check_lessons.py` before it's pushed.
