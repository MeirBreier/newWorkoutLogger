# Make a Gym Log plan with an AI

Gym Log reads workout plans from a plain `.txt` file. You can write one by hand from `plan-template.txt`, or let an AI assistant (Claude, ChatGPT, Gemini…) write it for you.

**How to use this file:**

1. Copy **everything below the line** into a chat with your AI.
2. Underneath it, describe your plan, or paste or attach one you already have (a PDF, a photo of a written plan, a list…).
3. Save the AI's answer as a `.txt` file, e.g. `my-plan.txt`.
4. In Gym Log, tap **Import plan file** (or Plan tab → **Import plan file…**). The app checks the file and points out any line it can't read. Send that message back to the AI to fix it.

---

## Instructions for the AI

You are converting a workout plan into a plain-text file for the Gym Log app. Output **only** the file contents, in one code block, with no explanation before or after. Follow this format exactly. The app is strict, and a line it can't read stops the plan from loading.

### General rules

- One item per line. Fields within a line are separated by ` | ` (a vertical bar).
- Lines starting with `//` are comments and are ignored.
- Blank lines are fine anywhere.
- Keep exercise names consistent and plain (e.g. `Lat pulldown`, not `LAT PULLDOWN!!`). The app matches history by exercise name.
- Don't invent medical advice. Only include warnings, pain rules or avoid lists that the person gave you.

### 1. Header (top of the file, before any `##` heading)

```
# Plan title                         required
> One-line description               optional
rest: 90                             optional · seconds of rest after a superset round / between sets
pain-ok: 3                           optional · pain (0–10) above this is flagged
pain-note: text                      optional · shown next to flagged pain
pain-month: text                     optional · shown if pain is logged for over a month
effort: week 1 | text                optional · effort cue; add more lines for later weeks
avoid: lift, lift, lift              optional · comma-separated; app warns if one is added
allow-first: lift                    optional · "first lift to bring back" (comma-separated)
urgent: text                         optional · red warning box at the top of the Plan tab
```

Advanced header lines (only if the plan calls for them):

```
unlock: ID | label | week 5 | condition
```
An optional upgrade the person turns on when ready. The app asks from that week on. `ID` is one word (letters, digits, `-` or `_`). Exercises use the ID as shown in section 3.

```
count: label | word, word | 4 | ID: 9
```
A weekly set counter. It counts sets of any exercise whose name contains one of the words. The `4` is the weekly target, and `ID: 9` is the target once unlock `ID` is on.

```
test: ID | label | instructions | value = meaning | value = meaning
```
A self-test with at least two answers. Checklist items can depend on the answer (see section 5).

### 2. Sections

Each section starts with a heading line:

```
## Day A                  any heading starting with "Day" → a workout
## Upper [day]            [day] makes any heading a workout
## Warm-up [warmup]       checklist shown at the start of every workout
## Evening [daily]        checklist shown every day on the Today screen
## Notes                  any other heading → reading text
```

Every section name must be unique. There must be at least one workout.

### 3. Workout lines (inside a workout section)

```
SLOT  Exercise name | TARGET | optional cue
```

- **SLOT** is a number, optionally followed by a letter: `1`, `2`, `2a`, `2b`.
  - Lines with the same number and letters `a`, `b`, `c` form a **superset**: one set of a, then b, then rest.
  - The slot can be left out; lines are then numbered automatically. Always include it if the exercise name starts with a number (e.g. `3  45° back extension`).
- **Exercise name**: alternatives the person can choose between are separated by ` / ` with spaces: `Leg press / Hack squat`. Don't use ` / ` for anything else in a workout line.
- **TARGET**: `SETSxREPS`, where REPS can be a range:
  - `3x8-12` · `3x10` · `2x15-20`
  - per side: `2x10/side`, `3x8-12/leg`, `3x10/arm`
  - seconds: `3x30s`
  - metres: `3x30m`, `3x30m/side`
- **Optional extra fields**, in any order after the target:
  - a cue, e.g. `Control the way down`
  - `if ID`: only include this exercise when unlock `ID` is on
  - `if not ID`: only include it when unlock `ID` is off
  - `ID: 3x15-20`: use this target instead when unlock `ID` is on

### 4. Checklist lines (inside `[warmup]` and `[daily]` sections)

```
Name | how much | x2 | optional note
```

- "How much" is free text: `5 min`, `2 × 15`, `6 / side`.
- `x2` means tick it twice a day. Use up to `x6`, or leave it out.
- `if TESTID=value`: only show the item for that test answer.

### 5. Reading text (any other section)

Plain lines become paragraphs, lines starting with `- ` become bullets, and `**text**` becomes bold.

### Complete example

```
# Upper / Lower
> 4 days a week · about 50 minutes

rest: 90
pain-ok: 3
effort: week 1 | Stop each set with ~3 reps left
effort: week 5 | Stop each set with 1–2 reps left
unlock: extra | Third set of arm work | week 5 | Only if recovery has been good.
count: Arm sets | curl, pushdown | 4 | extra: 6
test: hips | Hip flexor check | Lunge forward and hold 10 seconds. Tight at the front of the hip? | tight = Tight: do the hip flexor stretch daily. | fine = Fine: you can skip it.
avoid: behind-the-neck press

## Warm-up [warmup]
Easy bike | 5 min
Band pull-aparts | 2 × 15

## Day 1 Upper [day]
1  Bench press / Machine chest press | 3x6-10 | Shoulder blades pinned
2a Lat pulldown | 3x8-12
2b Seated cable row | 3x10-12
3a Cable curl | 2x10-15 | extra: 3x10-15
3b Triceps pushdown | 2x10-15 | extra: 3x10-15

## Day 2 Lower [day]
1  Leg press | 3x8-12
2  Romanian split squat | 3x8-12/leg
3  Lying leg curl | 3x10-15
4  Plank | 3x30s
5  Farmer carry | 3x30m
6  Hammer curl | 2x10-12 | if extra

## Daily [daily]
Walk | 20–30 min
Hip flexor stretch | 2 × 30 s / side | if hips=tight

## Notes
- **Progress:** top of the rep range on every set → add weight next time.
```

---

**My plan:**

(Describe it here, or paste or attach it.)
