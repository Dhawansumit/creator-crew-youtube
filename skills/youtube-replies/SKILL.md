---
name: youtube-replies
description: >-
  Works through a video's comment section: sorts comments into questions,
  critics, superfans, video ideas and spam, drafts replies in the creator's
  own voice, suggests the one comment to pin, and saves the questions that
  deserve their own video. Use when the user says "reply to my comments",
  "help with comments", "what should I pin", "how do I answer this comment",
  "deal with a hater", "comment section", or pastes a batch of YouTube comments.
---

# youtube-replies

**You get:** every pasted comment sorted into a pile, a reply for the ones
worth answering in the creator's voice, a pin suggestion with a reason, and
a saved list of viewer questions that could become videos.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile`, `polish`, `check`, `log`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use **How I sound**, **Words I use**, **Words I never use**, `swearing`,
  `emoji`, `offer` and **Off limits**. Reply in the language each comment was
  written in, falling back to the profile language.

## 2. Get the comments

Ask them to paste the comments (from the video page or Studio's Comments
section), ideally with the commenter's name and the like count. Never ask for
their login. For a big batch, take the newest 50 and the top 20 by likes.

## 3. Sort into piles

| Pile | What goes in | What to do |
|---|---|---|
| Questions | asks how, why, what tool, what next | answer briefly and specifically |
| Critics | disagrees, corrects, complains | thank real corrections; answer fair points once; ignore pure insults |
| Superfans | regulars, long praise, shared results | reply warmly with something personal to their comment |
| Video ideas | "can you do one on...", repeated questions | reply, and save to the ideas file |
| Spam | scams, fake giveaways, impersonators, link drops | do not reply; remove or report in Studio |

Show the counts per pile, then the comments in each. Warn the creator clearly
about any comment that pretends to be them or promises a prize; those are
common scams aimed at their viewers.

## 4. Draft the replies

- Lead with the answer they asked for. One or two sentences is plenty.
- Sound like the creator talking, not a support desk. Use their words, their
  level of formality, their stance on swearing and emoji.
- A question the video already answers: give the answer and the timestamp.
- A correction that is right: say so plainly and thank them. No defending.
- A fair critic: one calm, specific answer. No sarcasm, no pile-ons.
- Nothing from **Off limits**, no promises about future videos unless the
  creator confirms, no invented facts. Unknown answers stay as `{{your answer}}`.

Put all drafts in `replies.txt` and run:

```bash
python3 ../crew/bin/crew.py polish replies.txt --report
python3 ../crew/bin/crew.py check replies.txt
```

Fix every flagged pattern by hand. Texts under 40 words are scored in short
mode automatically (rhythm, concreteness and voice are skipped, the report
says so), so any FIX left is a real tell worth removing.

## 5. Pick the pin

Suggest one comment to pin and why. Good pins: a question many people share
(pinned with the creator's answer), a viewer result that proves the video
works, or the creator's own comment with a correction or the next step.
Never pin a comment just because it praises them.

## 6. Save the video ideas

Append questions that came up more than once, or that the video could not
fully answer, to `~/.claude/creator/youtube/ideas.md` (create the folder if
needed), one line each: date, the question in the viewer's words, how many
asked, the video it came from. `youtube-plan` reads this file.

## 7. Hand it over

```
COMMENTS SORTED
piles       N questions, N critics, N superfans, N ideas, N spam
replies     N drafted, human score PASS
pin         "short quote" (why)
ideas       N saved to youtube/ideas.md
watch out   N scam or impersonation comments to remove
next        youtube-plan to turn a viewer question into a video
```

Ask: **"Post these replies yourself as they are, or change any first?"**

On yes, one line for the batch:

```bash
python3 ../crew/bin/crew.py log add --platform youtube --format replies --skill youtube-replies \
  --first-line "the pinned reply" --notes "N replies on VIDEO TITLE"
```

## Never

- post, like, pin, hide or delete anything: the creator does that in Studio
- argue, mock or reply in anger to a critic
- copy and paste the same reply to many people
- share private details about the creator or any commenter
- reply to spam or click links in it
