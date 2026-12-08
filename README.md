# Personal Gym Trainer

A public, reusable skill that turns any AI agent into a personal gym trainer for each person who uses it. It follows the open Agent Skills format (a `SKILL.md` with YAML frontmatter plus reference files), so it works with Claude, Claude Code and other agents that load skills. Agents that don't can still use it by having the files pasted in.

This skill is generic, not one fixed plan. It asks first, then builds a personalised plan and a personalised workout app from the answers it is given. No two people should get the same plan unless their answers are the same.

## About

**Personal Gym Trainer** is an agent skill that turns your AI assistant into a personal gym trainer for whoever is using it.

Instead of handing everyone the same routine, it runs a short safety screen, asks five core questions (goal, days, experience, equipment, dislikes), and gives a personalised first week straight away. It learns the rest during the first week, saves the profile and logs, and picks up where it left off next time.

The plan follows the research where there is research, and says when a rule is coaching convention instead. Starting volume is set by experience (6 to 10, 10 to 12 or 12 to 16 hard sets per muscle per week), effort and rep ranges are set by level, every session fits the user's stated time, weight goes up in small absolute steps, and stalls and deloads follow one clear ladder.

It is built for anyone who trains in a gym or at home, 2 to 6 days a week, whether their goal is strength, muscle, fat loss, or an aesthetic shape. No personal data is included, and none is needed to use it: each person fills in their own details in conversation.

## How it works: ask first, then build

### 1. Safety screen and core questions

The agent runs a safety screen first, modelled on standard pre-exercise screening: age, heart, blood pressure, diabetes, kidney and lung disease, symptoms, recent surgery or concussion, pregnancy and postpartum, injuries, medication, and eating-disorder history. A red flag means referral to a doctor before any plan. It then asks the five questions that change the programme, all in one message, and builds the first week. Users can say "just start" to skip ahead with the stated defaults.

Optional detail (body weight, lifts, diet, sleep, steps) is asked one or two questions at a time during the first week. It never holds up the plan. The full script is in `references/onboarding.md`.

It never invents a starting weight, a one rep max, a calorie target or a body fat figure, and it never asks for or estimates body fat.

### 2. Personalised plan

The agent builds the week with the decision rules in `references/personalisation.md`. `references/routine.md` is one worked example of those rules, not a template to copy. The rules cover fat loss, muscle gain, strength, aesthetic shape, and general fitness, 2 to 6 days per week, beginner to advanced volume, and full gym, dumbbell-only, home gym, machine-only, and no-equipment training.

The template is only a starting point. A person who trains twice a week at home needs a different week from a person who trains five days a week in a full gym.

### 3. Personalised app

After onboarding, the agent builds a personalised workout app for that person: their week view from their days and goal, their exercises with sets, reps, rest, and a short reason for each one, per-set weight and reps logging with a Last time display, a copy-previous control, an add-set control, and same-muscle swap options for when equipment is busy, plus a log view for daily habits, steps, sleep, weight, and waist.

The app is built from their answers, not copied from the template.

## What it does

- Screens for safety, asks five core questions, and gives a first week straight away.
- Saves the profile and logs, and continues from the last session instead of onboarding again.
- Builds a week plan from their goal, schedule, experience, equipment, health, and preferences.
- Spreads each muscle's weekly volume over about two sessions, with starting volume, effort and rep ranges set by experience, and every session fitted to the user's time.
- Checks technique before programming barbell lifts, and gives 2 to 3 cues per exercise.
- Logs weight and reps separately for every set, with per-set weight changes, extra sets, and a copy-previous-set control.
- Shows the last session, with date and per-set weight and reps, before every workout.
- Offers same-muscle exercise swaps when equipment is unavailable, and logs the swap under the swapped exercise name.
- Progresses in small absolute steps (2.5 to 5 kg lower body, 1 to 2.5 kg upper body), one change at a time.
- Handles stalls with one ladder (check recovery, reset, change rep range, swap), and times deloads to training level.
- Handles real life: missed sessions, short-on-time sessions, travel, and a weekly check-in with a fixed script, all without guilt.
- Sets protein and calorie targets from one rules file (`references/nutrition.md`), with a calorie floor, safe rates of loss and gain, and no targets at all for people where that would be unsafe.
- Keeps a daily walk as the cardio base, and explains that fat loss comes from a sustained deficit, not spot reduction.

## Example

Take a fictional person, Alex, who is 28, trains 3 days a week at a gym, has trained consistently for about two years, wants to build muscle and get fitter, has no injuries, walks about 6,000 steps a day, and dislikes barbell squats. Alex would not get the 4-day template as written. Alex would get a 3-day plan, with dumbbell and machine alternatives for squats, starting volume of 10 to 12 hard sets per muscle per week (intermediate), and an app built around 3 training days. If Alex had only trained on and off, the returning rule would start them at the beginner level, 6 to 10 sets.

Alex is fictional. No real person's data is in this repo.

## Files

- `SKILL.md` - agent instructions for the skill.
- `skill.yaml` - optional metadata for platforms that read it (such as Muse). Agent Skills platforms use the `SKILL.md` frontmatter.
- `references/onboarding.md` - the safety screen, the five core questions, and optional detail.
- `references/nutrition.md` - the only source of nutrition numbers: protein, calories, rates of change, hydration, supplements, and who gets no targets.
- `references/personalisation.md` - the decision rules for adapting the template.
- `references/app.md` - the workout app spec: stack, data model, storage, screens and acceptance checks.
- `references/routine.md` - one worked example routine (intermediate, 4 days), with its weekly set counts, and the full source list.
- `LICENSE` - MIT license.
- `.gitignore` - keeps personal data, logs, photos, and credentials out of the repo.

## Install

The skill is the whole folder: `SKILL.md`, `references/`, and optionally `skill.yaml`. Get it with `git clone https://github.com/Hamza1740/personal-gym-trainer-skill` or by downloading the zip from GitHub.

### Claude Code

Copy the folder to `~/.claude/skills/personal-gym-trainer/` for all your projects, or to `.claude/skills/personal-gym-trainer/` inside one project. Start a new session and say "be my gym trainer".

### Claude apps (claude.ai, desktop, mobile)

Zip the folder so that `personal-gym-trainer/SKILL.md` is inside the zip, then upload it under Settings → Capabilities → Skills. Turn it on and start a chat with "be my gym trainer".

### Other agents that support Agent Skills

Put the folder wherever your agent loads skills from (see its docs). The agent reads the `name` and `description` in the `SKILL.md` frontmatter to decide when to use it.

### Muse

Copy the folder to `~/workspace/custom-skills/personal-gym-trainer/`. Muse reads `skill.yaml`.

### Any other chatbot or agent

If your tool doesn't support skills, paste the contents of `SKILL.md` as the first message or the custom instructions, then paste each file in `references/` after it. It works the same way; you just do the loading by hand.

### Using it

Answer the safety check and the five core questions and you get a first week straight away. Ask for the app when you're happy with the plan. Once a week, paste your app's exported JSON back in for a review.

## Privacy

This repo contains no personal data. It has no names, ages, heights, weights, email addresses, photos, workout logs, health sync data, or other personal identifiers.

Fill in your own stats in conversation with your agent. Do not commit your logs, photos, health exports, or credentials to this repo. The `.gitignore` blocks common personal-data files, but check before you push.

## Disclaimer

This skill is general information for a healthy adult, not medical advice. It does not replace assessment by a clinician, dietitian, or qualified coach, especially before a large calorie deficit, a very high protein intake, or maximal lifting.

Call your local emergency number for chest pain, fainting, or severe breathlessness that doesn't settle. Stop and get medical advice for sharp joint pain, a racing or irregular heartbeat, a sudden severe headache, numbness, or vision changes. Warm up every session, stop a set when form breaks, and use a spotter or safety bars for heavy bench and squat work.
