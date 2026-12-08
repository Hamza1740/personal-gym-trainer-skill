# Workout app spec

Build the app to this spec so it works the same way on any platform. Fill it with the user's own plan, never the worked example.

## Stack

- One self-contained HTML file with inline CSS and JavaScript. No build step, no framework, no outside libraries, no network requests.
- Mobile first: works one-handed on a phone at 360 px wide, with tap targets of at least 44 px and number inputs that open the numeric keypad (`inputmode="decimal"`).
- Works offline once opened.
- If the platform offers its own app or artifact storage, use it. Otherwise use `localStorage` under the key `pgt:v1`.

## Data model

Everything lives in one JSON object. The profile and log described in SKILL.md use the same format, so the app and the conversation can share data.

```json
{
  "version": 1,
  "units": "kg",
  "profile": {
    "goal": "muscle gain",
    "goal12w": { "text": "Bigger arms and shoulders", "marker": "+2 cm upper arm", "start": "2026-12-08", "checkWeeks": [4, 8, 12] },
    "safety": { "screenedOn": "2026-12-07", "flags": [] },
    "daysPerWeek": 3,
    "sessionMinutes": 60,
    "experience": "intermediate",
    "equipment": "full gym",
    "dislikes": ["barbell squat"],
    "bodyWeightKg": null,
    "assumptions": [ { "field": "bodyWeightKg", "value": "unknown", "reviewOn": "2026-12-14" } ]
  },
  "plan": {
    "blockStart": "2026-12-08",
    "deloadEvery": 6,
    "days": [
      {
        "id": "d1",
        "name": "Full body A",
        "order": 1,
        "exercises": [
          {
            "id": "goblet-squat",
            "name": "Goblet squat",
            "muscle": "quads",
            "sets": 3,
            "repMin": 8,
            "repMax": 12,
            "restSec": 120,
            "rir": "1-2",
            "why": "Quads and glutes without a barbell, which you said you dislike.",
            "cues": ["Elbows inside knees", "Sit between your heels", "Drive the floor away"],
            "warmup": [ { "pct": 50, "reps": 8 }, { "pct": 75, "reps": 4 } ],
            "swaps": ["Leg press", "Hack squat", "Bulgarian split squat", "Bodyweight split squat"]
          }
        ]
      }
    ]
  },
  "sessions": [
    { "id": "2026-12-08T18:05-d1", "date": "2026-12-08", "dayId": "d1", "status": "done", "notes": "", "pain": null, "minutes": 58 }
  ],
  "sets": [
    { "sessionId": "2026-12-08T18:05-d1", "date": "2026-12-08", "dayId": "d1", "exercise": "Goblet squat", "setNo": 1, "weight": 20, "reps": 12, "rir": 2, "extra": false, "skipped": false }
  ],
  "habits": [
    { "date": "2026-12-08", "steps": 6400, "sleepH": 7, "bodyWeightKg": null, "waistCm": null }
  ]
}
```

Rules:

- Use `null` for anything unknown. Never put in a made-up number.
- Log each set under the exercise name actually performed. A swap gets its own history.
- Every set belongs to a session by `sessionId`, so two sessions on the same day never collide.
- Warm-up sets are not logged as sets and never count as a best set.
- A planned set the user didn't do is saved with `skipped: true`, not left blank.
- `deloadEvery` is `null` for beginners (no planned deload).
- Dates are local `YYYY-MM-DD`.
- Weight units come from `units` (kg or lb). Never convert silently.

## Screens

1. **Next**: the home screen. Shows the next session in the queue ("Next: Upper B"), its focus, exercise count and estimated minutes, and a Start button. Sessions follow `order` and loop; they are not tied to weekdays, so a missed day never shows as missed. Below it, this week's sessions done (for example "2 of 4") and the current streak of weeks with every planned session done. Show a banner during a deload week, and a "Check-in due" banner every 7 days from `blockStart` with a "Copy check-in summary" button (sessions done, best sets, PRs, steps and sleep averages, weight trend, notes and pain flags, as short text to paste to the coach).
2. **Session**: one card per exercise showing the name, sets × reps range, rest, RIR, the reason and the technique cues.
   - A "Last time" line with the date and every set's weight × reps, or "not logged yet".
   - A "Today" target worked out from the progression rules: "Add weight: try 62.5 kg" when every set reached the top of the range last time, otherwise "Beat last time: same weight, one more rep on any set".
   - Warm-up rows for compounds, worked out from `warmup` and today's target weight, which the user ticks off. They are not saved as sets.
   - One row per working set with separate weight and reps inputs and an optional RIR picker (0 to 4). Each set is saved as soon as weight and reps are entered, with a "Saved" message for about 1 second.
   - A copy icon on every set row after the first, plus a double tap on the weight or reps box, which copy the previous set's weight and reps.
   - "+ Add set" adds an extra set (`extra: true`). An extra set can be removed; a planned set can be marked "skip".
   - A swap button lists the same-muscle swaps plus a free text box. Choosing one renames the card for this session and shows that exercise's own "Last time". Sets already logged keep the name they were logged under.
   - A rest timer starts when a set is saved, using the exercise's `restSec`, with +30 s and Skip buttons, a vibration where the phone allows it, and the time remaining shown even when the screen was locked.
   - Tapping a card enlarges it, and the enlarged view also shows "Last time" and "Today".
   - A session in progress is saved, so closing the page and coming back resumes it.
   - "Finish" shows a summary: duration, sets done, personal records (heaviest weight for given reps, or most reps at a given weight), a notes box, and a pain flag (where and how bad, 0 to 10). Any pain of 4 or more, or pain that was worse than last time, shows the line: "Tell your coach at the next check-in. Stop that exercise if it gets worse."
   - A "Short on time" button turns today's session into the 15 to 20 minute version: the main compound and one other exercise, 2 to 3 sets each.
3. **Habits**: today's steps, sleep, body weight and waist, plus any habits specific to the goal, with a 7-day average next to each. Body weight is optional and can be hidden.
4. **Progress**: for each exercise, the best set by session, PRs marked, and a flag when every set hit `repMax` at the target RIR ("ready to add weight"). Show the 12-week goal and its marker at the top, with the weeks done.
5. **Data**: units (kg or lb), export all data as JSON, import JSON (validate it, show a preview, then replace the data), and reset with a confirmation step. Show the line "Built from your answers on <date>."

## Updating the plan

- When the plan changes, replace only `plan` and keep `sets` and `habits`. Bump `blockStart` when a new block starts.
- Tell the user what changed. Unknown fields become known only when the user enters them.

## Acceptance checks before handing it over

- Open it, log two sets, reload the page, and confirm both sets are still there and the session resumes.
- Finish a session and confirm the next screen shows the following session in the queue, whatever the weekday.
- Log two separate sessions on the same day and confirm their sets stay apart.
- Log a session that hits the top of the rep range on every set, and confirm the next session shows an "Add weight" target with the right load step.
- Swap an exercise, log a set, and confirm it appears under the swapped name and not the original.
- Add an extra set and remove it. Try to remove a planned set and confirm it is blocked.
- Export, reset, import, and confirm the data comes back identical.
- At 360 px wide there is no horizontal scrolling, and every input works with the on-screen keyboard.
