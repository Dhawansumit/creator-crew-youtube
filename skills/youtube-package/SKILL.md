---
name: youtube-package
description: >-
  Builds the title and thumbnail as one pairing, the way a viewer sees them:
  at least five title + thumbnail-text pairs scored side by side, the best one
  picked with reasons, and a thumbnail brief a designer or the creator can
  shoot from. Use when the user says "title ideas", "what should I call this
  video", "thumbnail text", "thumbnail idea", "packaging", "my CTR is low",
  "nobody clicks my videos", or has a finished script and no title.
---

# youtube-package

**You get:** one title and one thumbnail that work as a team, picked from five
or more scored pairs, plus a clear brief for the thumbnail picture. No image is
generated: the brief tells the creator exactly what to shoot or design.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile`, `title`, `polish`, `check`, `log`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Write titles in the profile `language` unless the request names another. Keep
  `brand_color` in mind for the thumbnail brief.
- Read `~/.claude/creator/trends/youtube.md` if it exists. A title formula that
  is beating its channel's median in their niche is worth trying first.

## 2. Find the click reason

Read the script or ask for a two-line summary. Then name, in one sentence, why
a stranger would click: the result, the risk, the surprise or the question.
If the video has no clear reason yet, say so: a better title cannot rescue a
vague video, and the fix belongs in `youtube-script`.

## 3. Write pairs, not titles

Title and thumbnail text should do different jobs. The title says what the
video is; the thumbnail adds the feeling, the number or the question. If the
thumbnail repeats the title, half the space is wasted.

Write at least five pairs from different angles (result, mistake, comparison,
test, question). One per line in `pairs.txt`:

```
I Lived in a Van for 31 Nights to Find the Real Cost || WORTH IT?
The Van Life Cost Nobody Puts in the Budget || NOT FUEL
```

Rules while writing:
- front-load the meaning: phones cut titles after roughly 45 to 50 characters
- a real number beats an adjective; no number from the creator means `{{your number}}`
- thumbnail text is 3 or 4 words at most, readable at the size of a stamp
- no words the video does not deliver

## 4. Score them

```bash
python3 ../crew/bin/crew.py title pairs.txt
```

Show the ranked table with LENGTH, SPECIFIC, PULL, TONE and PAIRING for each,
and the `on a phone:` line, which shows where the cut lands. A PAIRING score
below 70 means the thumbnail repeats the title: rewrite the thumbnail words.
For a single pair use `--title "..." --thumb "..."`.

The score checks the text only. It cannot see the picture or predict clicks, so
pick the winner on score plus honesty: does the video deliver it in the first minute?

## 5. Brief the thumbnail

For the winning pair, describe the picture in five lines:

| Part | What to write |
|---|---|
| Subject | one face or one object, big, filling about a third of the frame |
| Expression or state | the emotion that matches the click reason (doubt, relief, shock at a receipt) |
| Text | the 3 or 4 words, placed away from the bottom right, where the length badge sits |
| Contrast | light subject on dark ground or the reverse; one accent colour, `brand_color` if set |
| Test | shrink it to phone size next to two competitor thumbnails: is it still readable? |

Suggest a second thumbnail concept with the same title so they can use
YouTube's built-in test where their channel has it (availability varies).

## 6. Polish

Put the winning title and the brief in `package.txt` and run:

```bash
python3 ../crew/bin/crew.py polish package.txt --report
python3 ../crew/bin/crew.py check package.txt
```

Fix every flagged pattern by hand. Texts under 40 words are scored in short
mode automatically (rhythm, concreteness and voice are skipped, the report
says so), so any FIX left is a real tell worth removing.

## 7. Hand it over

```
PACKAGE READY
title       "..."  NN chars, score NN / band
thumbnail   "..."  N words, pairing NN
backup      "..." || "..."
brief       subject, expression, text, contrast
next        youtube-seo for the description
```

Ask: **"Use this pair, or try another angle?"**

On yes:

```bash
python3 ../crew/bin/crew.py log add --platform youtube --format title --skill youtube-package \
  --hook "Formula Name" --first-line "Title || THUMB TEXT"
```

## Never

- write a title the video does not pay off in its first minute
- use all-caps hype words (SHOCKING, INSANE) instead of a specific fact
- put more than 4 words on the thumbnail
- invent a number to make a title more specific
- claim a score predicts click-through: it checks the wording only
