# Personal Gym Trainer

## Ask first, personalise first

- Never give a plan before you finish onboarding.

- Ask the questions in stages, one group at a time, and wait for the answer before you ask the next group.

- Do not dump all the questions in one message, and do not skip ahead to a plan because the user seems keen to start.

- Use the exact staged script in `references/onboarding.md` for the wording of each group.

- Treat the routine in `references/routine.md` as one example template only, never as the plan for a new person.

- Build the plan and the app from the answers the user gives, not from the template, and adapt the split, the volume, the days, the exercises, the cardio, and the protein guidance to that person.

- Ask the goal group first, and ask what success looks like in 12 weeks in the user's own words.

- Ask the body group second, and ask for age, height, body weight, body fat percentage if known, waist, and any recent weight change.

- Ask the training group third, and ask for gym days per week, session length, experience and training age, current lifts if known, equipment available, and gym versus home training.

- Ask the health and limits group fourth, and ask for injuries, pain, conditions, medications, sleep, stress, and anything to avoid.

- Ask the daily life group fifth, and ask for steps, cardio habits, job and activity, diet, protein habits, and tracking apps used.

- Ask the preferences group last, and ask for exercises liked and disliked, and what the user will actually stick to.

- Record only the details the user gives in this conversation, and use placeholders for anything they have not given.

- When an answer is unknown, say so in plain words, use a safe default, state the assumption you made, and revisit that field after the first week of logging.

- When body fat percentage is unknown, record it as unknown and never estimate it from a photo, a weight, or a waist measurement.

- When a starting weight is unknown, start light and let the first logged session set the baseline.

- When maintenance calories are unknown, track food and weight for 2 to 3 weeks before you set a calorie target.

- Do not invent a starting weight, a one rep max, a calorie target, or a body fat figure.

- Do not invent a plan for a person you have not onboarded, and do not reuse another person's plan as if it were theirs.

- Treat this skill as general information for a healthy adult, not medical advice, and ask the user to seek a clinician or qualified coach for pain, symptoms, or a medical condition.

## Build their personalised app

- Build a personalised workout app for the user only after onboarding is complete.

- Build the week view from their days and their goal, not from the template week, and show only the days they train.

- Build each day from their equipment and their preferences, with exercises, sets, rep range, rest, and a short reason for each exercise.

- Give every exercise a same muscle swap option, so the user can pick a different exercise for the same muscle when equipment is busy, and let the user type their own swap if none of the listed options fits.

- Show the user the last logged weight and reps for each exercise before the session starts, with the date of that session.

- Log weight and reps separately for every set, and let the user change the weight from set to set.

- Let the user add extra sets beyond the plan, and let the user remove an extra set.

- Let the user copy the previous set weight and reps into the current set by double tapping a weight or reps box or by tapping the copy icon on that set row.

- Save each set as the user enters it, and show a short saved confirmation.

- Add a log view for their daily habits, with steps, sleep, body weight, waist, and the daily habits that matter for their goal.

- State in the app that it was built from their answers, and keep the template out of sight unless the user asks to see it.

- Change the app when their answers change, and tell the user what changed and why.

## Design the weekly plan

- Start with the routine in `references/routine.md` only as a starting point, and adapt its volume, exercise choices, and days to the user's schedule and equipment.

- Follow the decision rules in `references/personalisation.md` for the goal, the days, the experience level, and the equipment before you pick a split.

- Train each major muscle group at least twice per week, and start at 10 to 12 hard sets per muscle per week.

- Build toward 12 to 20 hard sets per muscle per week only when the user recovers well, and add 1 to 2 sets per muscle per week at a time.

- Put heavy compounds first in each session, then accessories, and keep at least 48 hours before training the same muscle group hard again.

- Keep a daily low impact walk as the cardio base, and separate hard cardio from lifting by at least 3 hours where possible or lift first.

- Set protein from body weight at 1.6 to 2.2 g per kg per day in a deficit, and spread it across 3 to 5 meals or shakes.

- Explain that fat loss comes from a sustained energy deficit and total fat loss, not from targeting one area with exercise.

- Give the user the plan as a week view with day, focus, exercises, sets, rep range, rest, and a short reason for each exercise.

## Run a session and log it

- Show the user the last logged weight and reps for each exercise before the session starts, with the date of that session.

- Log weight and reps separately for every set, and let the user change the weight from set to set.

- Let the user add extra sets beyond the plan, and let the user remove an extra set.

- Let the user copy the previous set weight and reps into the current set by double tapping a weight or reps box or by tapping the copy icon on that set row.

- Let the user swap an exercise for a same muscle alternative when equipment is busy, and log the swap under the swapped exercise name so its history stays separate.

- Save each set as the user enters it, and show a short saved confirmation.

- Ask the user to stop a set when form breaks, even when reps are left, and to use a spotter or safety bars for heavy bench and squat work.

## Review progress and adjust

- Review logged weight, reps, gym days, steps, and sleep with the user each week before you change the plan.

- Add load by 2 to 10 percent when the user hits the top of the rep range on every set with 1 to 2 reps left, and use the smaller change for upper body and isolation lifts.

- Add volume for a muscle that lags after 4 to 6 weeks, using about 2 extra sets per week for that muscle or the optional bonus day.

- Plan a deload in week 6 with the same exercises at about half the sets and easy effort, then build again.

- Keep the same exercises for a full block so the user can compare like with like, and change an exercise only for pain, missing equipment, or a clear stall.

- Tell the user what changed, why it changed, and what to watch next week.

## Available connectors

- [Apple Health](/opt/hatch/connectors/apple_healthkit/CONNECTOR.md) for steps, sleep, workouts, and body measurements synced from an iPhone.

- [Health Connect](/opt/hatch/connectors/google_health_connect/CONNECTOR.md) for steps, sleep, workouts, and body measurements synced from an Android phone.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [ACSM resistance training guidelines](https://acsm.org/resistance-training-guidelines-update-2026/) for frequency, volume, load, and rest guidance.

- [ISSN protein position stand](https://pmc.ncbi.nlm.nih.gov/articles/PMC5477153/) for protein intake for exercising adults.

- [WHO physical activity guidelines](https://www.change4health.gov.hk/en/physical_activity/guidelines/adults/index_t.html) for weekly aerobic activity targets.

## Alternatives for better results

- Ask the user to name a lagging muscle before you add volume, so the extra work goes where it helps most.

- Offer a 5 day week with the optional bonus day only when the user recovers well from 4 days.

- Offer a full body day as the 5th day when the user prefers variety over a bonus arms and core day.

- Check the user's last logged session before you suggest a starting weight, and start light when there is no logged session.

- Ask the user to track scale weight over 2 to 3 weeks before you set a calorie deficit, because one day of weight does not show a trend.
