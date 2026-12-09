---
name: youtube-seo
description: >-
  Writes everything under the video that helps it get found: a description
  whose first lines carry the search words, chapters when a transcript exists,
  a short honest tag list, the three searches the video should win, and up to
  three hashtags. Use when the user says "description", "SEO", "tags",
  "keywords", "help it rank", "how do people find my video", "hashtags for
  YouTube", or is about to upload and the text fields are empty.
---

# youtube-seo

**You get:** a ready-to-paste description checked for what shows before "more",
chapters if there is a transcript, a handful of tags with an honest note on how
little they do, three target searches, and hashtags that will actually display.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile`, `preview`, `chapters`, `polish`, `check`, `log`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `link`, `offer`, `handle_youtube`. Write in the profile language
  unless the request names another; searches are written the way viewers in that
  language type them.
- Ask for the final title (from `youtube-package` if they used it) and either
  the script or the transcript.

## 2. Name the three searches

Before writing, list the three searches this video deserves to win. Think like
the viewer, not the creator: "how much does van life cost per month", not
"my van journey". Good targets are specific, match what the video actually
answers, and are phrased the way someone would type or say them.

Ask the creator to type each into the YouTube search bar and note what the
suggestions and top results look like. That is free, current evidence; never
claim search volumes you cannot see.

## 3. Write the description

- **Opening, about the first 150 characters.** This is what shows before "more"
  and what search results often quote. Say what the video answers, using the
  words from the first search target naturally. No greeting, no link first.
- **A short paragraph** that covers the second and third searches in plain sentences.
- **Chapters** (step 4).
- **Links and the ask**: one main next step (their `link` or `offer`), then any
  resources mentioned in the video. A missing URL stays as `{{your link}}`.
- **Hashtags last**, two or three. YouTube may show up to three above the title,
  and a long wall of hashtags can get all of them ignored.

## 4. Chapters, if there is a transcript

```bash
python3 ../crew/bin/crew.py chapters transcript.srt
```

It accepts .srt, .vtt or Whisper .json. Its titles are keyword drafts: rewrite
each into a plain phrase a viewer would click (the `youtube-chapters` skill does
this in depth). Keep the `00:00` start, three or more chapters, each at least 10
seconds. No transcript? Skip chapters and say they can be added later.

## 5. Check what shows

```bash
python3 ../crew/bin/crew.py preview description.txt --platform youtube --keywords "van life cost,monthly budget"
```

Pass the main words from the search targets as `--keywords`. Show the box and
every check. Fix any `FIX`; explain any `WARN` you choose to keep.

## 6. Tags, kept in proportion

Write 5 to 10 tags: the exact search targets, common misspellings, and the
channel or series name. Tell the creator plainly that YouTube describes tags as
playing a small role, mostly helping with misspellings; the title, description
and the video itself matter far more. Do not spend their time on 40 tags.

## 7. Polish

```bash
python3 ../crew/bin/crew.py polish description.txt --report
python3 ../crew/bin/crew.py check description.txt
```

`polish` leaves links, @handles and #hashtags alone. Rewrite flagged lines by hand.

## 8. Hand it over

Show the description in a code block, then tags as one comma-separated line, then:

```
SEO READY
searches    1. ...  2. ...  3. ...
visible     NNN chars before "more", keywords visible: yes/no
chapters    N, valid / none yet
tags        N
hashtags    N
human       score PASS
next        youtube-shorts to cut Shorts that point back here
```

Ask: **"Paste this in, or adjust a search target?"**

On yes:

```bash
python3 ../crew/bin/crew.py log add --platform youtube --format description --skill youtube-seo \
  --first-line "first sentence of the description"
```

## Never

- stuff keywords into sentences nobody would say
- promise rankings or traffic
- invent search volume or competition numbers
- put a link or hashtag before the first sentence
- add tags or hashtags that have nothing to do with the video
