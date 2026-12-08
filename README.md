# Personal Gym Trainer

A public, reusable skill, written for Muse (connector paths are Muse-specific; the rest works on any agent platform), that turns Muse into a personal gym trainer for each person who uses it.

This skill is generic, not one fixed plan. It asks first, then builds a personalised plan and a personalised workout app from the answers it is given. No two people should get the same plan unless their answers are the same.

## About

**Personal Gym Trainer** is a skill for Muse that turns Muse into a personal gym trainer for whoever is using it.

Instead of handing everyone the same routine, it runs a short safety screen, asks five core questions (goal, days, experience, equipment, dislikes), and gives a personalised first week straight away. It learns the rest during the first week, saves the profile and logs, and picks up where it left off next time.

The plan is evidence based: each major muscle group at least twice a week, starting volume set by experience (6 to 10, 10 to 12 or 12 to 16 hard sets per muscle per week), progression when the top of the rep range is hit with reps left, and deloads timed to training level. The app logs weight and reps for every set, shows what was done last time before each workout, and offers same-muscle swaps when equipment is busy.

It is built for anyone who trains in a gym or at home, 2 to 6 days a week, whether their goal is strength, muscle, fat loss, or an aesthetic shape. No personal data is included, and none is needed to use it: each person fills in their own details in conversation.

## How it works: ask first, then build

### 1. Safety screen and core questions

Muse checks age, heart symptoms, pregnancy, injuries and medications first. A red flag means referral to a doctor before any plan. It then asks the five questions that change the programme, all in one message, and builds the first week. Users can say "just start" to skip ahead with the stated defaults.

Optional detail (body weight, lifts, diet, sleep, steps) is asked one or two questions at a time during the first week. It never holds up the plan. The full script is in `references/onboarding.md`.

It never invents a starting weight, a one rep max, a calorie target or a body fat figure, and it never asks for or estimates body fat.

### 2. Personalised plan

Muse builds the week with the decision rules in `references/personalisation.md`. `references/routine.md` is one worked example of those rules, not a template to copy. The rules cover fat loss, muscle gain, strength, aesthetic shape, and general fitness, 2 to 6 days per week, beginner to advanced volume, and full gym, dumbbell-only, home gym, machine-only, and no-equipment training.

The template is only a starting point. A person who trains twice a week at home needs a different week from a person who trains five days a week in a full gym.

### 3. Personalised app

After onboarding, Muse builds a personalised workout app for that person: their week view from their days and goal, their exercises with sets, reps, rest, and a short reason for each one, per-set weight and reps logging with a Last time display, a copy-previous control, an add-set control, and same-muscle swap options for when equipment is busy, plus a log view for daily habits, steps, sleep, weight, and waist.

The app is built from their answers, not copied from the template.

## What it does

- Screens for safety, asks five core questions, and gives a first week straight away.
- Saves the profile and logs, and continues from the last session instead of onboarding again.
- Builds a week plan from their goal, schedule, experience, equipment, health, and preferences.
- Trains each major muscle group at least twice per week, with starting volume set by experience, built up only when recovery allows.
- Logs weight and reps separately for every set, with per-set weight changes, extra sets, and a copy-previous-set control.
- Shows the last session, with date and per-set weight and reps, before every workout.
- Offers same-muscle exercise swaps when equipment is unavailable, and logs the swap under the swapped exercise name.
- Progresses by the smallest available weight step (or adds reps) when the user hits the top of the rep range with 1 to 2 reps left.
- Times deloads to training level (week 6 for intermediates), at about half the sets.
- Sets protein at 1.4 to 2.0 g per kg per day (1.6 to 2.2 in a deficit), from the person's own body weight.
- Keeps a daily walk as the cardio base, and explains that fat loss comes from a sustained deficit, not spot reduction.

## Example

Take a fictional person, Alex, who is 28, trains 3 days a week at a gym, has trained consistently for about two years, wants to build muscle and get fitter, has no injuries, walks about 6,000 steps a day, and dislikes barbell squats. Alex would not get the 4-day template as written. Alex would get a 3-day plan, with dumbbell and machine alternatives for squats, starting volume of 10 to 12 hard sets per muscle per week (intermediate), and an app built around 3 training days. If Alex had only trained on and off, the returning rule would start them at the beginner level, 6 to 10 sets.

Alex is fictional. No real person's data is in this repo.

## Files

- `SKILL.md` - agent instructions for the skill.
- `skill.yaml` - skill name, title, description, and category.
- `references/onboarding.md` - the safety screen, the five core questions, and optional detail.
- `references/personalisation.md` - the decision rules for adapting the template.
- `references/app.md` - the workout app spec: stack, data model, storage, screens and acceptance checks.
- `references/routine.md` - one worked example routine (intermediate, 4 days), progression, deload, protein, cardio, and logging behaviour, with sources.
- `LICENSE` - MIT license.
- `.gitignore` - keeps personal data, logs, photos, and credentials out of the repo.

## How to use it in Muse

### As a local custom skill

1. Copy this folder to `~/workspace/custom-skills/personal-gym-trainer/` so it sits beside `SKILL.md` and `skill.yaml`.
2. Start a new Muse conversation.
3. Ask Muse to act as your gym trainer, for example: "Design my week from the personal-gym-trainer skill" or "Log today's workout".
4. Answer the safety check and the five core questions. You get a first week straight away. It will not invent starting weights, a one rep max, a calorie target, or a body fat figure.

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
