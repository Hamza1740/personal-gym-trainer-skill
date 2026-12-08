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
    "deloadWeek": 6,
    "days": [
      {
        "id": "d1",
        "name": "Full body A",
        "weekday": "Mon",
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
            "swaps": ["Leg press", "Hack squat", "Bulgarian split squat", "Bodyweight split squat"]
          }
        ]
      }
    ]
  },
  "sets": [
    { "date": "2026-12-08", "dayId": "d1", "exercise": "Goblet squat", "setNo": 1, "weight": 20, "reps": 12, "rir": 2, "extra": false }
  ],
  "habits": [
    { "date": "2026-12-08", "steps": 6400, "sleepH": 7, "bodyWeightKg": null, "waistCm": null }
  ]
}
```

Rules:

- Use `null` for anything unknown. Never put in a made-up number.
- Log each set under the exercise name actually performed. A swap gets its own history.
- Dates are local `YYYY-MM-DD`.
- Weight units come from `units` (kg or lb). Never convert silently.

## Screens

1. **Week**: only the user's training days, each showing its focus, the number of exercises and roughly how long it takes. Today's day is highlighted. Show a deload banner during the deload week.
2. **Session**: one card per exercise showing the name, sets × reps range, rest, RIR and the reason.
   - A "Last time" line with the date and every set's weight × reps, or "not logged yet".
   - One row per set with separate weight and reps inputs. Each set is saved as soon as both values are entered, with a "Saved" message for about 1 second.
   - A copy icon on every set row after the first, plus a double tap on the weight or reps box, which copy the previous set's weight and reps.
   - "+ Add set" adds an extra set (`extra: true`). An extra set can be removed; planned sets cannot.
   - A swap button lists the same-muscle swaps plus a free text box. Choosing one renames the card for this session and shows that exercise's own "Last time".
   - A rest timer starts when a set is saved, using the exercise's `restSec`.
   - Tapping a card enlarges it, and the enlarged view also shows "Last time".
3. **Habits**: today's steps, sleep, body weight and waist, plus any habits specific to the goal, with a 7-day average next to each.
4. **Progress**: for each exercise, the best set by session, and a flag when every set hit `repMax` at the target RIR ("ready to add weight").
5. **Data**: export all data as a JSON file, import a JSON file (validate it, show a preview, then replace the data), and reset with a confirmation step. Show the line "Built from your answers on <date>."

## Updating the plan

- When the plan changes, replace only `plan` and keep `sets` and `habits`. Bump `blockStart` when a new block starts.
- Tell the user what changed. Unknown fields become known only when the user enters them.

## Acceptance checks before handing it over

- Open it, log two sets, reload the page, and confirm both sets are still there.
- Swap an exercise, log a set, and confirm it appears under the swapped name and not the original.
- Add an extra set and remove it. Try to remove a planned set and confirm it is blocked.
- Export, reset, import, and confirm the data comes back identical.
- At 360 px wide there is no horizontal scrolling, and every input works with the on-screen keyboard.
