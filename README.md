# Gym Log

A workout log for iPhone. It works offline, follows your phone's light/dark setting, and tells you what to lift next. No plan is built in: you load your own after installing, so it stays on your phone.

## Install on your iPhone

The app has to be hosted at a web address before an iPhone can add it to the Home Screen. GitHub Pages is free:

1. Create a new **public** repo on github.com (e.g. `gym-log`). Skip the README, .gitignore and license options.
2. **Add file → Upload files**, and drag in every file from this folder (not the folder itself). Commit.
3. **Settings → Pages → Deploy from a branch →** `main`, `/ (root)` **→ Save**.
4. About a minute later the app is live at `https://YOUR-NAME.github.io/gym-log/`.
5. Open that address in **Safari** on your iPhone, then **Share → Add to Home Screen**.
6. **Only open the app from the home-screen icon from now on.** It keeps its own storage, separate from Safari.

After the first launch it also works with no signal.

**Updating:** upload the new `index.html` and `sw.js` over the old ones. The app fetches the update in the background; close and reopen it to see the change. Your data isn't affected.

## First launch: load your plan

You'll see a welcome screen with three options:

- **Import plan file:** pick your plan's `.txt` file from the Files app (iCloud Drive, AirDrop, etc.).
- **Paste plan text:** copy the plan from wherever you keep it and paste it in.
- **Start from a template:** a generic example you can edit.

The plan lives only on your phone, and backups include it. Keep your plan file somewhere private, not in this repo.

## Your data

- Everything stays on the phone. Nothing is sent anywhere.
- **Settings → Back up now** saves a `.json` file wherever you choose. The Today screen reminds you every few workouts.
- **Restore from backup** replaces everything on the phone with a backup. Use it when you get a new phone.
- **Export CSV** gives you a spreadsheet version.
- Rest times are never saved. The rest timer lives only in memory.

## Logging

By default you log with buttons:

- **Reps** and **Weight** boxes with − / + (or tap the number to type). They're pre-filled from last time and from the suggested weight.
- **Toggles for the next set:** *To failure · Easy · Warm-up · Per side · Bodyweight*.
- **For the exercise as a whole:** *Pain…* (0–10) and *Note…*
- **Same as last time** logs all of last time's sets in one tap.
- Tap a logged set to change or delete it.

### Typed shorthand (hidden option)

If you'd rather type, tap **Type it instead** under any exercise, or turn on **Settings → Type sets as text**. Then:

```
12@40            12 reps at 40
12@40, 12, 11    no @ = same weight as the set before
12@40x3          3 sets of 12 at 40
10@35/s          per side
8@bw  8@bw+25    bodyweight / bodyweight plus 25
10@bw-40         assisted (bodyweight minus 40)
45s  :45  1:30   holds
30m@50           distance (carries)
12@60kg          another unit for one set
w5@95            warm-up set (ignored for progress)
11!   12~        to failure / easy
p3               pain 3/10 for the exercise
// note          note for the exercise
```

The line under the box shows exactly what will be logged before you tap Log.

## Make your own plan

- **By hand:** copy [`plan-template.txt`](plan-template.txt), replace the example exercises with yours, and import it.
- **With an AI:** open [`MAKE-A-PLAN-WITH-AI.md`](MAKE-A-PLAN-WITH-AI.md), paste it into Claude, ChatGPT or any assistant, add your plan underneath, and save the answer as a `.txt` file.

## Plans

Plans are plain text. The full format is in the app under **Plan → How plan files work**. In short:

```
# Plan title
rest: 90
effort: week 1 | Stop each set with ~3 reps left

## Day A
1  Leg press / Hack squat | 3x8-12 | cue text      "/" = either-or
2a Incline press | 3x8-12                          a/b = superset
2b Row | 3x10-12

## Warm-up [warmup]
Bird dog | 6 / side
```

You can keep several plans and switch between them in the Plan tab. History is matched by exercise name, so keep names the same and your "last time" numbers carry over between plans.
