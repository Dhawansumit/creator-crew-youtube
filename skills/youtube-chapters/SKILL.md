---
name: youtube-chapters
description: >-
  Makes YouTube chapters from a transcript: finds where the topic changes,
  then turns the rough keyword titles into short, plain chapter names people
  want to jump to, and keeps the list valid so YouTube shows it. Use when the
  user says "chapters", "timestamps", "add timestamps to my description",
  "split my video into sections", "key moments", or shares an .srt, .vtt or
  Whisper transcript of a finished video.
---

# youtube-chapters

**You get:** a chapter list ready to paste into the description, with names a
viewer would click, built from where the topic really changes and checked
against the rules YouTube uses to display chapters.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile`, `chapters`, `preview`, `polish`, `check`, `log`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Write chapter names in the profile `language` unless the request names another.

## 2. Get the right transcript

The timestamps must match the video that gets uploaded. If the creator
transcribed the raw recording and then cut it (for example with `youtube-cuts`),
every time after the first cut has moved. Ask for a transcript of the final
export. Accepted: `.srt`, `.vtt`, or Whisper `.json`. Most editors and
transcription tools can export one of these; YouTube Studio can also give back
captions for an uploaded video.

## 3. Find the breaks

```bash
python3 ../crew/bin/crew.py chapters final.srt
```

It looks for long pauses where the words before and after change, and prints a
draft list plus a validity line. To ask for a specific number of chapters, add
`--target 6`. Rough guide: one chapter per two or three minutes of video, and
never a chapter for a 15-second aside.

Show the raw output so the creator sees where the breaks fall.

## 4. Rename every chapter

The draft titles are keywords (`Pause / Recording / Single`), not names. Read
the transcript around each timestamp and write a name that:

- says what the viewer gets in that section, in 2 to 6 words
- uses words a viewer would search or scan for ("Fuel for 2,400 miles", not "Part 2")
- keeps the first one honest: `00:00` can be "The 31-night test" or "Why I tried this", not "Intro" when the opening carries content
- differs from its neighbours, so the list reads like a table of contents

If a break lands mid-sentence or splits one idea in two, move it to the nearest
clean start in the transcript and say which one you moved and why.

## 5. Keep it valid

YouTube shows chapters only when, roughly: the first timestamp is `00:00`,
there are at least three, and each lasts at least 10 seconds. The tool checked
its own draft; after your edits, check again by eye and with:

```bash
python3 ../crew/bin/crew.py preview description.txt --platform youtube
```

The `chapters` line must read `ok`. Use `MM:SS` (or `H:MM:SS` past an hour),
one per line, in time order, with nothing else on the line before the time.

## 6. Polish

Put the list in `chapters.txt`, then:

```bash
python3 ../crew/bin/crew.py polish chapters.txt --report
python3 ../crew/bin/crew.py check chapters.txt
```

A bare list is short, so it is scored in short mode (rhythm and voice are
skipped). Act on tells and filler flags. After editing titles by hand, run
`python3 ../crew/bin/crew.py chapters chapters.txt --validate` to confirm the
list is still valid.

## 7. Hand it over

```
CHAPTERS READY
count       N chapters over MM:SS
valid       00:00 start, 3+, each 10s+
moved       N breaks adjusted by hand
source      final.srt (matches the uploaded cut: yes/no)
next        youtube-seo to wrap them in the description
```

Ask: **"Paste these in, or rename any?"**

On yes:

```bash
python3 ../crew/bin/crew.py log add --platform youtube --format chapters --skill youtube-chapters \
  --first-line "00:00 first chapter name" --notes "N chapters"
```

## Never

- build chapters from a transcript of a different cut than the upload
- leave keyword drafts or "Part 1 / Part 2" as names
- promise chapters will appear: YouTube decides, and it can take a while
- name a chapter for something the section does not contain
