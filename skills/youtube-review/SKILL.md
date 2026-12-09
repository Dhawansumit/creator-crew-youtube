---
name: youtube-review
description: >-
  Reviews a YouTube channel from its own numbers: imports a YouTube Studio
  export, ranks videos by how far they beat the channel's own median, reads
  click-through rate and average view duration where the export has them,
  connects results to the title and hook formulas in the creator's log, and
  ends with the single most important fix. Use when the user says "review my
  channel", "audit my YouTube", "why isn't my channel growing", "what's
  working on my channel", "look at my analytics", or shares a Studio CSV.
---

# youtube-review

**You get:** an honest read of their recent videos ranked against their own
baseline, what the winners have in common, and ONE fix to work on next, saved
where `youtube-plan` will build the coming week around it.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile`, `stats`, `log`, `report`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `audience`, `language`, and **Proof I can use** only as context.

## 2. Get the export

In YouTube Studio, open Analytics, switch to **Advanced mode** (top right), pick
the Content view with a date range covering at least 10 uploads, and use the
export button to download as CSV. Studio menus change; if theirs differs, ask
what they see. The download is often a zip; the file they want is usually
called `Table data.csv`.

That file starts with a **Total** row. The toolkit skips it automatically; if
the post count in the output looks one too high, check that row anyway.

Add columns before exporting if they are not shown: impressions,
impressions click-through rate, and average view duration.

## 3. Import and rank

```bash
python3 ../crew/bin/crew.py stats table-data.csv --platform youtube --save
```

It finds the title, date and views columns itself and prints `columns used`;
check they are right. It ranks by **multiple of the channel's own median**, so
a video at 2.0x did twice their usual views. `--save` keeps a copy in
`~/.claude/creator/stats/youtube.csv` for `report`. Use `--top 10` on bigger channels.

The tool does not score click-through rate or view duration. Read those columns
from the CSV yourself and add them to the table: CTR tells you about the
title and thumbnail, average view duration tells you about the video itself.

## 4. Connect it to what they shipped

```bash
python3 ../crew/bin/crew.py log list --platform youtube --last 30 --json
```

Match logged titles and first lines to videos in the export. For each matched
video, note the hook formula from the log next to its multiple. Look for:
- formulas whose videos sit above 1.0x versus below
- high CTR with low view duration: the packaging promises more than the video gives
- low CTR with good view duration: a good video nobody clicks, so fix packaging
- topics or formats that repeat among the 2x+ videos

If they post on other platforms too, `python3 ../crew/bin/crew.py report` shows
all saved stats side by side.

## 5. Choose ONE fix

From everything above, pick the single change most likely to matter for the
next video. Say what the evidence was, what to do differently, and how they
will know it worked (a number from their own export to watch). Everything else
goes in one short "later" list, at most three items.

Write the fix to `~/.claude/creator/youtube/focus.md` (create the folder if
needed): date, the fix, the evidence, the number to watch. `youtube-plan` reads it.

Too few videos (under about 8) means patterns are guesses; say so.

## 6. Hand it over

Show the ranked table (title, multiple, views, CTR, average view duration,
logged formula), then:

```
CHANNEL REVIEWED
videos      N, median NN,NNN views
winners     N at 2x+ their median
pattern     what the winners share
ctr / avd   which one is the weak link
ONE FIX     one sentence
watch       the number that shows it worked
next        youtube-plan builds next week around this fix
```

Ask: **"Plan next week around this fix?"**

Nothing new is logged here; the review reads the log. A direct connection to
YouTube's own analytics could be a future add-on; this version works only from
exports the creator downloads.

## Never

- invent or estimate numbers the export does not contain
- give twenty fixes: one, with a short "later" list
- compare their numbers with other channels' averages
- ask for their Google or YouTube password
