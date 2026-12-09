---
name: youtube-plan
description: >-
  Plans a YouTube week that fits the hours the creator really has: usually one
  main video, something lighter, and Shorts cut from the main video, on their
  posting days and in their timezone. Writes the shared plan file and a
  calendar file they can import. Use when the user says "plan my week",
  "YouTube schedule", "content calendar", "what should I upload this week",
  "upload schedule", "how often should I post", or "plan my videos".
---

# youtube-plan

**You get:** a week of YouTube work sized to their hours, each item with a date,
time, format and working title, saved to `~/.claude/creator/plan.md` and turned
into `plan.ics` for their calendar app.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile`, `log`, `calendar`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `hours_per_week`, `posting_days`, `timezone` and `language`. If
  `hours_per_week` or `posting_days` is empty, ask once and offer to save the
  answer with `python3 ../crew/bin/crew.py profile set hours_per_week 8`.
- Never assume a timezone. If `timezone` is empty, ask.

## 2. Gather what feeds the week

Read whichever of these exist:
- `~/.claude/creator/youtube/focus.md`: the one fix from `youtube-review`. It shapes the main video.
- `~/.claude/creator/youtube/ideas.md`: viewer questions saved by `youtube-replies`.
- `~/.claude/creator/trends/youtube.md`: winning shapes in their niche.
- `~/.claude/creator/stats/youtube.csv`: if it shows a best weekday, prefer it.
- `python3 ../crew/bin/crew.py log list --platform youtube --last 10`: avoid repeating last week.

## 3. Size the week to their hours

Ask how long one main video takes them, from idea to upload. Use their answer,
not a guess. Without one, start from these rough shapes and adjust:

| Hours a week | A week that fits |
|---|---|
| under 5 | one main video every other week; in between, 2 Shorts cut from the last one |
| 5 to 10 | one main video and 2 or 3 Shorts cut from it |
| 10 to 20 | one main video, one lighter video (Q&A, update, short tutorial), 3 Shorts |
| 20 or more | two main videos or one main plus a series episode, Shorts from both |

The Shorts come from the main video (`youtube-shorts`) so they cost minutes,
not hours. If the plan does not fit, cut items; do not squeeze more in.

## 4. Lay out the days

- Put the main video on their strongest posting day.
- Space Shorts across the other days, starting a day or two after the main
  upload so each one can point back to it.
- Add the work blocks too (script, record, edit) as their own lines, so the
  calendar holds the making, not only the publishing.
- Times are in their profile timezone. If there is no evidence for a time, pick
  one and say it is a starting point to test.

## 5. Write the plan file

`~/.claude/creator/plan.md` is shared with the other platforms. Keep any lines
that are not YouTube; replace only this week's YouTube lines. One line per item:

```
2026-12-12 10:00 | youtube | record | Film the van budget video
2026-12-15 17:00 | youtube | video | What 31 nights in a van cost
2026-12-17 12:00 | youtube | short | The fuel number nobody expects
```

Format: `YYYY-MM-DD HH:MM | youtube | format | working title`. The time may be
left out (the calendar then uses 09:00, or pass `--default-time`).

## 6. Make the calendar file

```bash
python3 ../crew/bin/crew.py calendar ~/.claude/creator/plan.md
```

It writes `plan.ics` next to the plan, using the profile timezone. Use
`--minutes 90` for longer blocks or `--timezone` only if they ask for another
zone. Tell them to open the file to import it into their calendar app.

## 7. Hand it over

Show the week as a table (day, time, format, title, est. hours), then:

```
YOUTUBE WEEK PLANNED
fits        NN of NN hours
main        Day HH:MM  "working title"
lighter     Day HH:MM  "..." / none
shorts      N, cut from the main video
built on    focus fix / viewer question / trend
calendar    plan.ics written
next        youtube-script for the main video
```

Ask: **"Lock this in, or move something?"**

Nothing is logged at planning stage: the log records approved drafts, and each
item is logged by its own skill when its draft is approved.

## Never

- plan more hours than `hours_per_week`
- hard-code a timezone, day or time the profile does not support
- delete another platform's lines from `plan.md`
- promise that a posting time will grow the channel
