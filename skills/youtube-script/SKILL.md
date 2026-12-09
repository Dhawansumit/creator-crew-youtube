---
name: youtube-script
description: >-
  Turns one idea into a long-form YouTube script that holds attention: five
  scored openings, a cold open that starts on the good part, marked re-hooks
  through the middle, a payoff placed where it keeps people watching, and a
  timing check against the length they want. Also writes YouTube Shorts scripts
  on request. Use when the user says "write my video", "script this", "YouTube
  script", "what do I say in the intro", "turn this idea into a video", "help
  me plan what to say on camera", or "write a Short about...".
---

# youtube-script

**You get:** a script written for the ear, with an opening that beat four
alternatives, a re-hook roughly every minute to minute and a half, the main
payoff placed on purpose, and a beat sheet that matches the length they asked for.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). Uses `profile`, `hook`, `timing`, `polish`, `check`, `log`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. If it says `NO PROFILE YET`,
  run the `crew` skill's setup first.
- Use `language`, `speaking_wpm`, `swearing`, the **How I sound** samples and
  **Proof I can use**. Write in the profile language unless the request names another.
- If `~/.claude/creator/trends/youtube.md` exists, read it: title and opening
  formulas that are beating their channels right now come first.

## 2. Pin the promise

A long video still makes one promise. Before writing, know three things:
what the viewer walks away with, why they should believe this creator, and
the length they want (default 10 minutes). Missing any of them? Ask once, in one message:

> What will someone know or be able to do by the end, what happened to you that
> proves it, and roughly how long should it run?

Proof they did not give stays as `{{your number}}` and gets flagged in the hand-over.

## 3. Five openings, scored

Open `../crew/data/hooks.json` and pick five **different** formulas that suit
the promise. Write each as the first two or three spoken sentences (up to about
12 seconds out loud), one opening per line, in `openings.txt`:

```bash
python3 ../crew/bin/crew.py hook openings.txt --platform youtube --detail
```

Show the ranked table with each one's weakest check. Under 55 at the top means
the promise is fuzzy, not the wording: go back to step 2.

## 4. The cold open (first 30 seconds)

- Line one is the winning opening. No greeting, no channel name, no "in this video".
- Then the stakes or the proof in one breath: why this matters to the viewer.
- Then the map: what they get and roughly when. Plant one open question that the
  video answers later, and say that it will be answered.
- The subscribe ask never goes here. If they want one, put it right after a payoff.

## 5. The spine, with retention marks

Split the body into sections, one idea each, in the order that builds. In the
script file, mark structure on their own lines in square brackets so the timing
tool skips them:

- `[re-hook]` before a line that renews interest: a new question, a teaser
  of what is coming, a surprising number. Place one every 60 to 90 seconds.
- `[payoff]` before the line that answers the cold-open question. Land it
  after the halfway point but well before the end, then give a smaller second
  payoff so people who stay are rewarded.
- `[b-roll ...]` for visuals, `[screen] TEXT` for on-screen words.

Spoken style: contractions, short sentences, words they would say to a friend.
Anything that needs a breath in the middle of a sentence gets split. The ending is short: one line of recap and one next step, ideally a
specific other video.

## 6. Check the length and the pacing

```bash
python3 ../crew/bin/crew.py timing script.txt --platform youtube --target 600
```

`--target` is in seconds. Fix every flag: a first sentence over about 15
seconds, beats over about 14 seconds, three beats in a row with nothing
concrete, length more than 15% off target, and any stretch over 90 seconds
without a `[re-hook]` (the tool measures those gaps for you). Re-run until it
prints `CLEAN`.

## 7. Polish

```bash
python3 ../crew/bin/crew.py polish script.txt --report
python3 ../crew/bin/crew.py check script.txt
```

Rewrite every flagged pattern by hand in their voice. The draft is shown only
after `check` says PASS.

## 8. Hand it over

Show the script, then the re-hook and payoff times, then:

```
VIDEO SCRIPT READY
opening     [formula] score / band
length      M:SS at NNN wpm, N beats   (target M:SS)
re-hooks    N, longest gap M:SS
payoff      at M:SS
human       score PASS
gaps        N {{placeholders}} to fill
next        youtube-package for the title and thumbnail
```

Ask: **"Record this, or change something first?"**

On yes:

```bash
python3 ../crew/bin/crew.py log add --platform youtube --format video --skill youtube-script \
  --hook "Formula Name" --first-line "the opening line"
```

## Shorts mode

When they ask for a Short, keep the same steps with these changes: score with
`hook --platform short` (the first sentence must land in about 3 seconds), skip
re-hooks, put the payoff before the last few seconds, end on a line that echoes
the opening so a replay feels seamless, and time it with
`timing script.txt --platform short --target 40`. Log with `--format short`.

## Want the finished video?

If the user wants the video file made for them, save the approved script as a
storyboard (spoken lines only, one per line; `[screen]` lines become notes):

```bash
python3 ../crew/bin/crew.py storyboard save script.txt
```

Then say "make the video": the **Creator Crew Video** skill (`crew-video`)
picks it up and renders it with voice and captions (short or wide). If that skill is
not installed, tell the user it is a separate free install.

## Never

- invent results, numbers or quotes to fill a section
- open with a greeting, a sponsor read or a subscribe ask
- promise something in the cold open the script never pays off
- stretch a script to hit a length: cut the target instead
- post or upload anything: the creator records and publishes
