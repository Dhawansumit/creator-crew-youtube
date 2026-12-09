---
name: youtube-trends
description: >-
  Finds what is working in the creator's YouTube niche right now by ranking
  videos on how far they beat their own channel's usual views, not on raw
  views, so a small channel's breakout counts as much as a big channel's.
  Saves a trend file the other YouTube skills read, and names the formats and
  title formulas that are winning. Use when the user says "what's working on
  YouTube", "trending in my niche", "video ideas from competitors", "outliers",
  "what should my next video be", or "research my niche".
---

# youtube-trends

**You get:** a ranked list of the videos in their niche that most outperformed
their own channel, the title formulas and formats behind them, and a saved
trend file that `youtube-script`, `youtube-package` and `youtube-plan` use.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile` and `trends`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `audience` and `language`. Search in the language their viewers use.

## 2. Collect 10 to 30 videos

Raw views mislead: a big channel's ordinary upload beats a small channel's
breakout. So each video is compared with its own channel's typical views.

Help the creator pick 5 to 10 channels in their niche, mixing sizes, including
some smaller than theirs. For each channel, open the Videos tab sorted by
latest, look at the last 10 or so regular uploads (skip Shorts and live streams),
and write down the middle view count: that is the `median`. Then note any of
those videos that clearly stand out.

If you can browse, you may gather the numbers yourself from public pages; say
where each came from. Never fill a number you did not see.

Save it as `yt-trends.tsv`, tab separated, with this header:

```
channel	subscribers	median	views	hook	url
@vanbudget	52000	14000	310000	I lived in a van for 31 nights. Here is the real cost.	https://...
@tinywheels	3000		41000	Stop buying solar panels before you watch this	https://...
```

`hook` is the video title. Leave `median` empty if unknown; the tool then falls
back to views per subscriber, a weaker comparison it marks with `*`.

## 3. Rank and save

```bash
python3 ../crew/bin/crew.py trends yt-trends.tsv --platform youtube --save
```

Default cut-off is 2x the channel's median; with few rows use `--min 1.5`.
It writes `~/.claude/creator/trends/youtube.md`. Show the formula counts and
the table.

## 4. Read what is winning

The tool labels title formulas from `../crew/data/hooks.json`; many titles come
back `unclassified`, which is normal. Go beyond it and look across the winners for:

- **Title shapes**: a test, a cost reveal, a comparison, a mistake, a number list
- **Formats**: tutorial, experiment, story, review, reaction, documentary
- **Length**: ask the creator to note video length for the top five; see if a range dominates
- **Thumbnails**: ask them to describe the top five (face or object, text, colours)
- **Timing**: anything tied to a season, a release or a news moment that will fade

Only call something a pattern if it shows up in at least two winners. One
outlier is a story, not a trend.

## 5. Turn it into ideas

Give three video ideas for this creator that borrow a **winning shape**, not a
topic or title. Each idea: working title, the shape it borrows, why it fits
their niche and proof. Their own story beats a copy.

Add a short note under the saved file's tables (open
`~/.claude/creator/trends/youtube.md` and append a `## Notes` section) with the
patterns from step 4, so later skills see them.

## 6. Hand it over

```
YOUTUBE TRENDS SAVED
sample      N videos from N channels
outliers    N at 2x+ their own median
top         NN.Nx  @channel  "title"
formulas    Name (N), Name (N)
formats     what keeps showing up
ideas       3, each borrowing a winning shape
next        youtube-script or youtube-plan
```

Ask: **"Want the strongest idea scripted, or planned into next week?"**

Nothing is logged here: research is not something they publish. The ideas are
logged when their scripts are approved.

## Never

- rank by raw views alone
- copy a competitor's title, thumbnail or script
- invent view counts, medians or subscriber numbers
- call a single video a trend
