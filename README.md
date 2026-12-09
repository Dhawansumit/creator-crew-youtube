<div align="center">

# Creator Crew for YouTube

**An AI content team for your YouTube channel, running inside Claude.**

Eleven skills that plan your week around the hours you have, write scripts with scored hooks, pair titles with thumbnails, build valid chapters, find the Shorts hiding in your long videos, turn a transcript into an edit list, and read your retention graph. In your voice, in your language.

![License: MIT](https://img.shields.io/badge/license-MIT-6d4aff)
![Claude skills](https://img.shields.io/badge/Claude-skills-0f9d8a)
![No API keys](https://img.shields.io/badge/API%20keys-none-2f6fe4)
![Any language](https://img.shields.io/badge/language-any-d93b62)

<img src="assets/crew-flow.svg" alt="How the Creator Crew YouTube agents work together" width="100%">

</div>

## Start here (2 minutes, no coding)

**1. Install.** Pick whichever matches how you use Claude:

| You use | Do this |
|---|---|
| **Claude Code** (terminal or desktop app) | Type `/plugin marketplace add Dhawansumit/creator-crew-youtube` then `/plugin install creator-crew-youtube@creator-crew-youtube` |
| **Claude Code, the lazy way** | Paste `https://github.com/Dhawansumit/creator-crew-youtube` into Claude and say *"install these skills"* |
| **Manual** | `git clone https://github.com/Dhawansumit/creator-crew-youtube.git` then copy everything in `skills/` into `~/.claude/skills/` |

**2. Set up once.** Type `/crew`. Claude asks two short rounds of questions (what you post about, who for,
which language, your timezone, how many hours a week) and asks for 2 or 3 of your own posts so it learns how
you sound. You only do this once: every skill reads the same profile.

**3. Just ask.** Commands are optional. Plain sentences work:

> *"find the Shorts in this transcript and write a new first line for each"*

Nothing is ever posted for you. The crew drafts, checks and plans. You post.

## The 11 skills

| Skill | What it does |
|---|---|
| `/youtube-script` | One idea into a script: scored hooks, a cold open, retention beats, timed to your pace. |
| `/youtube-package` | Title and thumbnail text as one pairing, ranked, with how the title reads on a phone. |
| `/youtube-seo` | The description, the chapters, a few useful tags, and the searches this video should win. |
| `/youtube-chapters` | Chapters from your transcript, checked against YouTube's rules so they actually show. |
| `/youtube-shorts` | Finds self-contained Shorts inside a long video and writes a new first line for each. |
| `/youtube-cuts` | An edit list from your transcript: dead air, filler and retakes, with timecodes. |
| `/youtube-retention` | Reads your retention export: the opening drop, the sharp drops, the steady fade, and what you said there. |
| `/youtube-trends` | Outlier videos in your niche, ranked against each channel's own median. |
| `/youtube-plan` | A week that fits your hours: one main video, a lighter piece, Shorts cut from the main one. |
| `/youtube-replies` | Sorts your comments, drafts replies, picks the one to pin, saves video ideas. |
| `/youtube-review` | Reads your Studio export and ends with the one fix that matters most. |
| `/crew` | Shared home base: your profile, the polish pass, and which skill to use next. |

## Checked by real tools, not vibes

Every pack ships `crew.py`, one toolkit with 17 commands. It runs on plain Python 3.8+ with no installs,
no network and no API keys. The skills call it for you, but you can run it yourself too.

Shorts are found inside your long videos from the transcript alone, with nothing uploaded:

```
$ python3 skills/crew/bin/crew.py shorts transcript.srt --count 2
SHORTS HIDING IN THIS VIDEO  (20-55s, best first)

1. 03:27 - 04:01  (34s)  score 88
   opens with: "Here is the mistake that cost me two thousand subscribers."

2. 03:04 - 03:27  (23s)  score 88
   opens with: "Here is the mistake that cost me two thousand subscribers."
```

Every draft also passes through the **polish** step before you see it. It removes AI filler phrases and
the hidden characters that keyboards never type. Unlike simple find-and-replace cleaners, it **keeps** the
joiners that emoji such as family and flag sequences need, and the ones that Hindi, Bengali, Arabic and
other scripts use inside words:

```
$ python3 skills/crew/bin/crew.py polish draft.txt --report
We use solid tools, it's a big shift.

------------------------------------------------------------
POLISH REPORT  (language: en)
  hidden characters removed: 0
  typography fixes: 3
       1 x em dash
       2 x curly single quote
  word swaps: 4
       1 x "in today's fast-paced world" -> '(cut)'
       1 x 'game-changer' -> 'big shift'
       1 x 'leverage' -> 'use'
       1 x 'robust' -> 'solid'
```

## What makes Creator Crew different

- **Set up once.** Your voice, language and timezone live in one profile that every skill reads.
- **Any language.** Set it in your profile, or override per request (*"write this one in Spanish"*). Checks that
  only make sense in English are skipped, and the report says so.
- **Your week lands in your calendar.** Plans export to a `.ics` file with reminders for Google, Apple or Outlook calendars.
- **Learns from your own numbers.** Import the analytics export from the app; the crew compares each post with
  *your* median, not someone else's follower count, and links results to the hook formulas you used.
- **Real files, not just text.** Chapters are validated before you paste them, edit lists come with timecodes, and plans render to a calendar file.
- **Honest by design.** No invented numbers, results or testimonials. Missing proof shows up as `{{your number}}`.
- **Tested.** `python3 -m unittest discover tests` runs the toolkit's test suite.

## Your data stays yours

Everything the crew remembers lives in `~/.claude/creator/` on your own machine: your profile, a log of what you
approved, your plan, trend notes and imported stats. Nothing is uploaded, and no social media login is ever needed.

## Tutorials

Video walkthroughs (installing, first setup, and each skill) are coming soon and will be linked here.

## FAQ

**Does it post for me?** No. It never asks for your passwords. You stay in control of what goes out.

**Do I need to know Python?** No. Claude runs the tools. You just talk to it.

**Windows?** Yes, anywhere Claude Code and Python 3.8+ run.

**Can I change the word lists or hook formulas?** Yes. They are plain JSON in `skills/crew/data/`, and you can add
your own words in `~/.claude/creator/lexicon-<language>.json` without touching the repo.

## License

MIT. See [LICENSE](LICENSE).
