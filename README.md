# Personal Gym Trainer

A public, reusable skill for Muse that turns Muse into a personal gym trainer for each person who uses it.

This skill is generic, not one fixed plan. It asks first, then builds a personalised plan and a personalised workout app from the answers it is given. No two people should get the same plan unless their answers are the same.

## About

**Personal Gym Trainer** is a skill for Muse that turns Muse into a personal gym trainer for whoever is using it.

Instead of handing everyone the same routine, it starts by asking about that person in stages: their goal and what they want to become, their body and training background, their health and limits, their daily life, and what they will actually stick to. Only after that does it build their plan and their workout app.

The plan is evidence based: each major muscle group at least twice a week, 10 to 12 hard sets per muscle per week to start, progression when the top of the rep range is hit with reps left, and a deload in week 6. The app logs weight and reps for every set, shows what was done last time before each workout, and offers same-muscle swaps when equipment is busy.

It is built for anyone who trains in a gym or at home, 2 to 6 days a week, whether their goal is strength, muscle, fat loss, or an aesthetic shape. No personal data is included, and none is needed to use it: each person fills in their own details in conversation.

## How it works: ask first, then build

### 1. Staged onboarding

Muse asks questions in stages, one group at a time, and waits for each answer before moving on. It never dumps all the questions at once, and it never skips to a plan.

The six groups, in order, are:

1. **Goal** — what the person wants to become, in their own words, and what success looks like in 12 weeks.
2. **Body** — age, height, body weight, body fat percentage if known, waist, and any recent weight change.
3. **Training** — gym days per week, session length, experience and training age, current lifts if known, equipment available, and gym versus home training.
4. **Health and limits** — injuries, pain, conditions, medications, sleep, stress, and anything to avoid.
5. **Daily life** — steps, cardio habits, job and activity, diet, protein habits, and tracking apps used.
6. **Preferences** — exercises liked and disliked, and what the person will actually stick to.

The full question script is in `references/onboarding.md`.

If an answer is unknown, Muse records it as unknown, uses a safe default, states the assumption, and revisits it after the first week. It never invents a starting weight, a one rep max, a calorie target, or a body fat figure.

### 2. Personalised plan

After onboarding, Muse adapts the example template in `references/routine.md` to that person, using the decision rules in `references/personalisation.md`. The rules cover fat loss, muscle gain, strength, aesthetic shape, and general fitness, 2 to 6 days per week, beginner to advanced volume, and full gym, dumbbell-only, home gym, machine-only, and no-equipment training.

The template is only a starting point. A person who trains twice a week at home needs a different week from a person who trains five days a week in a full gym.

### 3. Personalised app

After onboarding, Muse builds a personalised workout app for that person: their week view from their days and goal, their exercises with sets, reps, rest, and a short reason for each one, per-set weight and reps logging with a Last time display, a copy-previous control, an add-set control, and same-muscle swap options for when equipment is busy, plus a log view for daily habits, steps, sleep, weight, and waist.

The app is built from their answers, not copied from the template.

## What it does

- Asks for the person's starting point in stages, before giving any plan.
- Builds a week plan from their goal, schedule, experience, equipment, health, and preferences.
- Trains each major muscle group at least twice per week, starting at 10 to 12 hard sets per muscle per week, and builds toward 12 to 20 only when recovery allows.
- Logs weight and reps separately for every set, with per-set weight changes, extra sets, and a copy-previous-set control.
- Shows the last session, with date and per-set weight and reps, before every workout.
- Offers same-muscle exercise swaps when equipment is unavailable, and logs the swap under the swapped exercise name.
- Progresses load by 2 to 10 percent when the user hits the top of the rep range with 1 to 2 reps left.
- Plans a deload in week 6 at about half the sets, then builds again.
- Uses protein at 1.6 to 2.2 g per kg of body weight per day in a deficit, worked out from the person's own body weight.
- Keeps a daily walk as the cardio base, and explains that fat loss comes from a sustained deficit, not spot reduction.

## Example

Take a fictional person, Alex, who is 28, trains 3 days a week at a gym, has trained on and off for a year, wants to build muscle and get fitter, has no injuries, walks about 6,000 steps a day, and dislikes barbell squats. Alex would not get the 4-day template as written. Alex would get a 3-day plan, with dumbbell and machine alternatives for squats, a volume starting at 10 to 12 hard sets per muscle per week, and an app built around 3 training days.

Alex is fictional. No real person's data is in this repo.

## Files

- `SKILL.md` - agent instructions for the skill.
- `skill.yaml` - skill name, title, description, and category.
- `references/onboarding.md` - the staged question script, one group at a time.
- `references/personalisation.md` - the decision rules for adapting the template.
- `references/routine.md` - one example template routine, progression, deload, protein, cardio, and logging behaviour, with sources.
- `LICENSE` - MIT license.
- `.gitignore` - keeps personal data, logs, photos, and credentials out of the repo.

## How to use it in Muse

### As a local custom skill

1. Copy this folder to `~/workspace/custom-skills/personal-gym-trainer/` so it sits beside `SKILL.md` and `skill.yaml`.
2. Start a new Muse conversation.
3. Ask Muse to act as your gym trainer, for example: "Design my week from the personal-gym-trainer skill" or "Log today's workout".
4. Answer the onboarding questions when asked, one group at a time. The skill uses placeholders until you do, and it will not invent starting weights, a one rep max, a calorie target, or a body fat figure.

### From GitHub

1. Clone this repo, or download it as a zip.
2. Copy the folder into `~/workspace/custom-skills/` as above.
3. Use it the same way in Muse.

## Privacy

This repo contains no personal data. It has no names, ages, heights, weights, email addresses, photos, workout logs, health sync data, or other personal identifiers.

Fill in your own stats in conversation with Muse. Do not commit your logs, photos, health exports, or credentials to this repo. The `.gitignore` blocks common personal-data files, but check before you push.

## Disclaimer

This skill is general information for a healthy adult, not medical advice. It does not replace assessment by a clinician, dietitian, or qualified coach, especially before a large calorie deficit, a very high protein intake, or maximal lifting.

Stop and seek medical advice for chest pain, severe breathlessness, dizziness, fainting, or sharp joint pain. Warm up every session, stop a set when form breaks, and use a spotter or safety bars for heavy bench and squat work.
