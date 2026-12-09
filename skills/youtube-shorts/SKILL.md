---
name: youtube-shorts
description: >-
  Finds the Shorts already sitting inside a long video. Scans the transcript
  for self-contained moments, gives exact in and out points, writes a new
  scored first line for each so it works without the long video around it,
  and adds a caption. Use when the user says "make Shorts from this", "clip
  this video", "find Shorts in my video", "repurpose my long video", "cut this
  into vertical clips", or shares a long-form transcript and wants short pieces.
---

# youtube-shorts

**You get:** three to five Short candidates from one long video, each with trim
points to the tenth of a second, a fresh opening line that scored well for a
Short, a timing check, and a caption ready to paste.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile`, `shorts`, `hook`, `timing`, `polish`, `check`, `log`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `speaking_wpm`, `cta_keyword` and the **How I sound** samples.
  Pass the profile language to the scan with `--lang` when it is not English.

## 2. Scan the transcript

Ask for the transcript of the long video (`.srt`, `.vtt` or Whisper `.json`),
ideally of the edited version so the times match the file they will cut from.

```bash
python3 ../crew/bin/crew.py shorts video.srt --json
```

Defaults: 20 to 55 second windows, five picks. Widen with `--min 15 --max 60`,
change the number with `--count 3`. Shorts can now run longer than a minute on
YouTube, but the moments that travel are usually far shorter, so keep the
default range unless the creator asks.

Use the `--json` output for the exact `start`, `end` and `seconds`, and show
the plain list (run without `--json`) so the creator sees the scores. If two
picks open with the same sentence, keep the stronger and drop the other.

## 3. Judge each candidate

A Short has to make sense to someone who never saw the long video. For each pick ask:
- Does it start mid-thought? The tool notes it ("starts mid-thought").
- Does it end on a full stop, not on "and then in the next part..."?
- Is there one clear point, with a number, name or example in it?

Drop any that fail and say why. Two good Shorts beat five weak ones.

## 4. Write a new first line for each

The original first sentence was written for the middle of a long video. Write
three replacement openers per Short, from different formulas in
`../crew/data/hooks.json`, one per line in `short-hooks.txt`:

```bash
python3 ../crew/bin/crew.py hook short-hooks.txt --platform short --detail
```

The first sentence must land in about 3 seconds. Keep the winner. The creator
can record it as a new line, or, if they cannot re-record, use it as large
on-screen text over the original first second.

## 5. Check each Short's timing

Write the Short as it will play: the new opener, then the kept transcript lines,
with any `[screen] TEXT` lines. Then:

```bash
python3 ../crew/bin/crew.py timing short-1.txt --platform short --target 35
```

Set `--target` to the clip length. Fix flags where you can (a trim, a tighter
opener). For loops: if the last line can echo a word from the opener, say so.

## 6. Caption and polish

For each Short write a caption: one line saying what it shows, under about 100
characters, plus up to two specific hashtags. Then point viewers to the full
video: Studio lets many channels link a Short to a related video (the option
name and availability change, so tell them where you would look, not a promise).

```bash
python3 ../crew/bin/crew.py polish short-1.txt --report
python3 ../crew/bin/crew.py check short-1.txt
```

## 7. Hand it over

For each Short show: trim points, new opener, timing verdict, caption. Then:

```
SHORTS READY
found       N candidates, kept N
best        MM:SS.s to MM:SS.s  (NNs)  opener score NN / band
openers     N new lines, N to re-record, N as on-screen text
human       score PASS
next        youtube-plan to slot them into the week
```

Ask: **"Cut these, or swap one out?"**

On yes, one line per approved Short:

```bash
python3 ../crew/bin/crew.py log add --platform youtube --format short --skill youtube-shorts \
  --hook "Formula Name" --first-line "the new opener" --notes "from MAIN VIDEO at MM:SS"
```

## Want AI footage or the finished Short?

Offer two routes once the script is approved:

**Cinematic AI footage** (Higgsfield, Google Flow or Veo, Kling, Runway, or similar):
follow `../crew/data/shot-prompts.md`. Write one style block (look, light,
character), then one shot prompt per spoken line (9:16), and the voice-over
text for ElevenLabs or another AI voice. If a video or voice tool is connected in
this session, offer to send the prompts after the user approves the shot list and
the cost; otherwise hand them over ready to paste. When the clips come back,
**Creator Crew Video** joins them with the voice-over and captions:
`python3 ../crew-video/video.py join shots/ --voice-file voiceover.mp3 --script script.txt --size short`.

**Your own recording:** after filming, Creator Crew Video cuts the pauses and
retakes and adds captions (`video.py edit`).

For a simple captioned video with the built-in voice, save the script with
`python3 ../crew/bin/crew.py storyboard save script.txt` and say "make the video".
Creator Crew Video is a separate free install; if it is missing, say so.

## Never

- cut a clip that needs the long video to make sense
- change the meaning of what the creator said by trimming
- invent a number for the new opener that the clip does not support
- touch the video file: the creator trims in their editor
