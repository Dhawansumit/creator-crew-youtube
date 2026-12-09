---
name: youtube-niche
description: >-
  Helps someone choose what their YouTube channel should be about. Asks a few
  questions about interests, skills, time and goals, proposes three to five
  niche options, checks each one against real videos that are outperforming
  right now, recommends one, and hands over ten starter video ideas with scored
  hooks. Use when the user says "help me pick a niche", "what should my channel
  be about", "I want to start a YouTube channel", "is this niche good", "faceless
  channel ideas", or seems unsure what to post.
---

# youtube-niche

**You get:** a channel direction you can actually sustain, backed by evidence
from videos that are working right now, plus ten first video ideas ready for
`youtube-script`.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

`python3 ../crew/bin/crew.py profile --json`. If a niche is already set, ask
whether they want to test a new direction or sharpen the current one. No
profile yet? That is fine here: this skill can come first, and its answers will
fill the profile at the end.

## 2. Ask five questions, in one message

1. What could you talk about for an hour without notes? (two or three things)
2. What do people already ask you for help with, at work or with friends?
3. How many hours a week can you give to the channel, honestly?
4. Face on camera, voice only, or fully faceless?
5. What do you want from it in a year: income, clients for a business, a
   personal brand, or fun?

Also note their language and where most of their viewers would live, from the
profile or by asking.

## 3. Propose three to five niches

Each option must be specific enough to picture the first ten videos. "Fitness"
is not a niche; "strength training for desk workers over 40" is.

For each, write one compact card:

```
NICHE      name, in one line
VIEWER     who watches, and the problem they have
FORMATS    what the videos look like (tutorial, story, list, review, Shorts)
FIT        why this suits the creator's answers
MONEY      realistic ways it earns (ads, sponsors, affiliate links, own product, clients)
EFFORT     hours per video for this creator's setup; faceless friendly or not
```

Never promise income figures. Say how a niche *can* earn, not what it *will*.

## 4. Check each niche against real evidence

Demand is proven by videos that beat their own channel's usual views, not by
big channels doing big numbers.

For each niche, collect 5 to 10 recent videos into a TSV with the header:

```
account	followers	median	views	hook	url
```

(`account` is the channel, `followers` its subscribers, `median` its typical
views per video, `hook` the video title.) If a browser tool is available, do
the searching yourself; otherwise ask the user to paste what they see on
YouTube search for the niche's main keywords. Then rank:

```bash
python3 ../crew/bin/crew.py trends niche-a.tsv --platform youtube --min 1.5
```

Record per niche: how many videos beat 2x their channel median, how small the
smallest outperforming channel is (small channels winning means room for a
newcomer), and which title formulas keep showing up.

## 5. Score and recommend

Score each niche from 1 to 5 on five things and show the table:

| Niche | Demand | Room for newcomers | Fit | Money paths | Can make 50 videos? | Total |
|---|---|---|---|---|---|---|

Recommend one, in two sentences, and name the runner-up. If evidence is thin
for every option (few outliers found), say so plainly and suggest a quick
test: three Shorts in each of the top two niches, judged by `youtube-review`.

## 6. Ten starter ideas

For the recommended niche, write ten video ideas: a mix of searchable
(how-to, comparisons) and shareable (stories, opinions). For each, a title and
a spoken hook. Score the hooks together:

```bash
python3 ../crew/bin/crew.py hook hooks.txt --platform youtube
```

Polish the list before showing it (`polish --report`, then `check`).

## 7. Hand over

```
NICHE PICKED
niche       the recommendation
evidence    N outlier videos found, smallest winning channel N subscribers
runner-up   the second choice
first video the strongest idea, hook score NN
next        youtube-plan to schedule the first two weeks
```

Ask: **"Lock this niche in, or explore another?"**

On yes, save it to the profile (show the values first):

```bash
python3 ../crew/bin/crew.py profile set niche "the niche"
python3 ../crew/bin/crew.py profile set audience "the viewer"
python3 ../crew/bin/crew.py log add --platform youtube --format research --skill youtube-niche --status research --first-line "niche: ..."
```

## Never

- promise views, subscribers or income
- judge demand by raw views alone
- recommend a niche the creator said they cannot sustain
- invent example videos or numbers: every row in the evidence comes from a real video
