---
name: youtube-cuts
description: >-
  Builds an edit list from a raw recording's transcript: dead air, filler-only
  moments and fluffed takes, each with exact start and end times, plus a plain
  walkthrough for applying it in CapCut, DaVinci Resolve, Premiere Pro or
  Descript. Never edits the video itself. Use when the user says "edit list",
  "find my mistakes", "cut the ums", "remove dead air", "rough cut", "speed up
  my editing", "where did I mess up", or shares a transcript of raw footage.
---

# youtube-cuts

**You get:** a list of every pause, filler moment and repeated take worth
cutting, with times precise enough to find in the timeline, how much shorter
the video gets, and steps for their editor. The media file is never touched.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile` and `cuts`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Talk to them in the profile `language`. The filler detection is tuned for
  English; for other languages, say that only pauses and repeats are reliable.

## 2. Get a transcript of the raw recording

They need an `.srt`, `.vtt` or Whisper `.json` of the **unedited** recording,
with timestamps per line. Most editors can export captions as `.srt`, and
Whisper runs locally for free. Ask which editor they use; it decides step 5.

## 3. Run the scan

```bash
python3 ../crew/bin/crew.py cuts raw.srt
python3 ../crew/bin/crew.py cuts raw.srt --json
```

The first prints the readable list (times to a tenth of a second) and the
before and after length. The second gives the same cuts as data, handy if the
user wants a spreadsheet or another tool to read them.

What the three kinds mean:

| Kind | What it found | Check before cutting |
|---|---|---|
| DEAD AIR | a pause longer than the floor (default 0.7s) | some pauses are for effect; keep those |
| FILLER | a line that is only "um", "so yeah", "basically" | safe in nearly every case |
| RETAKE | a line that starts the same as the next one | the first take is usually the fluffed one; confirm by ear |

Too many tiny pause cuts makes speech feel rushed. For a calmer edit, raise the
floor: `--floor 1.5`. The tool also counts filler words inside sentences; those
need trimming by hand in the editor.

## 4. Turn it into an edit decision list

Present a numbered table: number, start, end, kind, note, keep or cut. Mark as
"keep?" anything that could be deliberate (a dramatic pause, a repeated line
that is a callback). Cut from the **end of the timeline backwards** so earlier
times do not shift while they work.

## 5. Apply it in their editor

These are manual steps; nothing here imports automatically, and menus move
between versions, so describe the idea and let them find the exact button.

- **CapCut:** move the playhead to each start time, split, move to the end time,
  split, delete the piece. Repeat from the last cut to the first.
- **DaVinci Resolve:** add a marker at each start time (in the Edit page), then
  blade at each marker and its end time and ripple delete the gap.
- **Premiere Pro:** add markers at each start time, then razor and ripple delete.
  Premiere's text-based editing can also delete pauses from the transcript panel.
- **Descript:** the transcript is the timeline. Find each line from the list and
  delete the words; its own filler and gap tools may catch the same things.

Tell them to watch the result once at normal speed: a list from text cannot
hear a breath cut too tight.

## 6. Hand it over

```
EDIT LIST READY
cuts        N  (N dead air, N filler, N retake)
saves       NN.Ns   MM:SS -> MM:SS
keep?       N to decide by ear
inside      N filler words to trim by hand
editor      steps for [their editor]
next        youtube-chapters once the final cut is exported
```

Ask: **"Want this as a checklist you can tick off while editing?"**

Nothing is logged here: the edit list is a working note, not something they
publish. The video gets logged when its script or package is approved.

## Never

- open, change or re-encode the media file
- promise that a project file, plug-in or import will do the cuts for them
- cut a pause or repeat that was clearly on purpose without flagging it
- give times from the rounded list when exact ones are available
