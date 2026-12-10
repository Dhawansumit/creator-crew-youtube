<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Creator Crew for YouTube: your AI content team">
</p>

<p align="center">
  <a href="#-get-started-in-60-seconds"><img src="https://img.shields.io/badge/Install-in%2060%20seconds-ff0033?style=for-the-badge" alt="Install in 60 seconds"></a>
  <a href="#-see-it-work"><img src="https://img.shields.io/badge/See%20it-work-1f2330?style=for-the-badge" alt="See it work"></a>
  <a href="#-meet-your-crew"><img src="https://img.shields.io/badge/Meet%20the-crew-1f2330?style=for-the-badge" alt="Meet the crew"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-ff0033" alt="MIT">
  <img src="https://img.shields.io/badge/Claude-skills-0f9d8a" alt="Claude skills">
  <img src="https://img.shields.io/badge/API%20keys-none-2f6fe4" alt="No API keys">
  <img src="https://img.shields.io/badge/language-any-6d4aff" alt="Any language">
  <img src="https://img.shields.io/badge/tests-passing-22c55e" alt="Tests passing">
</p>

<p align="center"><b>12 Claude skills that plan, write, check and improve your YouTube content.<br>
In your voice. In your language. You approve everything, you post.</b></p>

<br>

## ✨ See it work

<p align="center"><img src="assets/demo.svg" width="100%" alt="The crew scoring hooks and checking a draft"></p>

<p align="center"><sub>Every score above is calculated by the toolkit that ships in this repo. Run it yourself and get the same numbers.</sub></p>

## 🚀 Get started in 60 seconds

<p align="center"><img src="assets/steps.svg" width="100%" alt="Install, set up once, ask, you post"></p>

**🖥️ In the Claude desktop app**

1. Copy this page's address: `https://github.com/Dhawansumit/creator-crew-youtube`
2. In Claude, open **Plugins** → **Add** → **Add marketplace**
3. Paste the address and click **Sync**
4. Click **Install** next to *Creator crew youtube*

> Typing `/plugin` in a normal chat does not work. Use the Plugins screen, or the Code tab below.

**⌨️ In Claude Code** (the terminal, or the Code tab in the desktop app)

```
/plugin marketplace add Dhawansumit/creator-crew-youtube
```

```
/plugin install creator-crew-youtube@creator-crew-youtube
```

Then type **`/crew`** once. Claude asks what you post about, who it's for, your language and timezone,
and asks for 2 or 3 of your own posts so it learns how you sound.

<details>
<summary><b>Other ways to install</b></summary>

- **Paste and go:** paste `https://github.com/Dhawansumit/creator-crew-youtube` into Claude Code and say *"install these skills"*.
- **Manual:** `git clone https://github.com/Dhawansumit/creator-crew-youtube.git`, then copy everything in `skills/` into `~/.claude/skills/`.

</details>

**Then just ask.** No commands to memorise:

> *"I want to start a YouTube channel, help me pick a niche"*
>
> *"write a Short about my Wi-Fi going down and talking to my family"*
>
> *"write the script for my video on growing a channel from zero"*
>
> *"give me 5 title and thumbnail pairs for this video"*
>
> *"find the Shorts hiding in this transcript"*
>
> *"why are people leaving my video at minute 3?"*

## 🎬 Cinematic AI footage? Planned here.

Approve a script, and the crew also writes a **shot list with prompts** for Higgsfield, Google Flow or Veo,
Kling or Runway (same character and look in every shot) plus the **voice-over text** for ElevenLabs.
Then **[Creator Crew Video](https://github.com/Dhawansumit/creator-crew-video)**, a separate free skill, joins the clips
with your voice-over and captions into a finished Short or video. It also edits your own recordings.

## 🧑‍🤝‍🧑 Meet your crew

<p align="center"><img src="assets/crew.svg" width="100%" alt="The skills, grouped by job"></p>

<details>
<summary><b>What every skill does</b></summary>

| | Skill | What it does |
|---|---|---|
| **Plan** | `/youtube-niche` | Not sure what your channel should be? Niche options checked against real outlier videos, one pick, ten first ideas. |
| | `/youtube-plan` | A week that fits your hours: one main video, a lighter piece, Shorts cut from the main one. |
| | `/youtube-trends` | Outlier videos in your niche, ranked against each channel's own median. |
| **Create** | `/youtube-script` | One idea into a script: scored hooks, a cold open, re-hooks, timed to your pace. |
| | `/youtube-package` | Title and thumbnail text as one pairing, ranked, with how the title reads on a phone. |
| | `/youtube-seo` | The description, the chapters, a few useful tags, and the searches this video should win. |
| | `/youtube-chapters` | Chapters from your transcript, checked so YouTube accepts them. |
| | `/youtube-shorts` | Finds self-contained Shorts inside a long video and writes a new first line for each. |
| **Edit** | `/youtube-cuts` | An edit list from your transcript: dead air, filler and retakes, with timecodes. |
| | `/youtube-replies` | Sorts your comments, drafts replies, picks the one to pin, saves video ideas. |
| **Measure** | `/youtube-retention` | Reads your retention export: the opening drop, sharp drops, the steady fade. |
| | `/youtube-review` | Reads your Studio export and ends with the one fix that matters most. |
| **Home** | `/crew` | Your profile, the polish pass, and which skill to use next. |

</details>

## 🗣️ Sounds like you, not like AI

<p align="center"><img src="assets/polish.svg" width="100%" alt="Before and after: AI-sounding draft versus a human draft"></p>

Every draft goes through **polish** and **check** before you see it:

- **Cuts the filler** that makes text sound generated ("leverage", "game-changer", "in today's fast-paced world"...).
- **Fixes hidden characters** that keyboards never type, while **keeping** emoji sequences and the joiners that Hindi, Bengali, Arabic and other scripts need.
- **Scores the result** from 0 to 100 and flags patterns that need a human touch, so the final version sounds like *you*.

## 🔁 How the crew works together

<p align="center"><img src="assets/crew-flow.svg" width="100%" alt="How the agents hand work to each other"></p>

## 💡 Why creators pick Creator Crew

<table>
<tr><td width="33%" valign="top"><h3>🎬 Shorts found for you</h3>Self-contained clips spotted in your long videos, with timecodes.</td><td width="33%" valign="top"><h3>🧭 Finds your niche</h3>Channel ideas checked against videos that beat their channel's usual.</td><td width="33%" valign="top"><h3>✂️ Edit list in seconds</h3>Dead air, filler and retakes from your transcript, timecoded.</td></tr>
<tr><td width="33%" valign="top"><h3>📉 Retention explained</h3>Where viewers left, and what you were saying at that moment.</td><td width="33%" valign="top"><h3>🏷️ Titles that pair</h3>Title and thumbnail checked as one unit, including the phone view.</td><td width="33%" valign="top"><h3>🌍 Any language</h3>Script in yours, or switch per video.</td></tr>
</table>

## 🖥️ Where it works

| Where | Works? |
|---|---|
| **Claude Code** in the terminal, the Claude desktop app (Code tab), VS Code or JetBrains, on **Windows, Mac or Linux** | ✅ Everything, including your saved profile |
| **Claude Code on the web** (claude.ai/code) | ⚠️ Add the plugin from your claude.ai plugin settings. Writing and checks work; your profile is not kept on your computer |
| **Claude chat** in the browser or desktop app (upload skills as a ZIP) | ⚠️ Writing and checks work; your profile is not remembered between chats |
| **Phone apps** | ❌ Not supported for setup |

<sub>Windows: Claude Code runs natively; installing Git for Windows is recommended. Python 3.8+ is needed for the built-in checks.</sub>

## 🔒 Your data stays yours

Everything the crew remembers lives in `~/.claude/creator/` on **your** machine: your profile, what you approved,
your plan and your stats. Nothing is uploaded. No social media login is ever needed.

## ❓ FAQ

<details>
<summary><b>Does it post for me?</b></summary>

No. It never asks for your passwords and never posts. It drafts, checks and plans. You stay in control.
</details>

<details>
<summary><b>Do I need to know how to code?</b></summary>

No. Claude runs everything. You just talk to it in plain words.
</details>

<details>
<summary><b>Does it work in my language?</b></summary>

Yes. Set your language once in your profile, or ask for a different one on any request.
Checks that only make sense in English are skipped automatically, and the report says so.
</details>

<details>
<summary><b>Windows? Mac? Linux?</b></summary>

All of them. Anywhere Claude Code and Python 3.8+ run. No installs, no API keys.
</details>

<details>
<summary><b>Can I change the word lists or hook formulas?</b></summary>

Yes. They are plain JSON files in `skills/crew/data/`. You can also add your own words in
`~/.claude/creator/lexicon-<language>.json` without touching the repo.
</details>

## 🛠️ Under the hood

The skills call `crew.py`, one toolkit with 18 commands on plain Python. Run `python3 skills/crew/bin/crew.py -h`
to see them, and `python3 -m unittest discover tests` to run the test suite.

## 📺 Tutorials

Video walkthroughs are coming soon and will be linked here.

<br>

<p align="center"><sub>MIT licensed. See <a href="LICENSE">LICENSE</a>.</sub></p>
