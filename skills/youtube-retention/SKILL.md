---
name: youtube-retention
description: >-
  Reads the audience-retention curve of one video and says where viewers left
  and why: how many left in the opening, single steep drops tied to what was
  being said at that moment, a slow fade through the middle, and spots people
  rewatched. Ends with the fixes in order of payoff. Use when the user says
  "retention", "why do people stop watching", "audience retention graph",
  "average view duration is low", "where do viewers drop off", or shares a
  retention CSV from YouTube Studio.
---

# youtube-retention

**You get:** a plain reading of one video's retention curve, each drop matched
to the words on screen at that moment, and three fixes in the order that
recovers the most viewers, for this video's next cousin.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). This skill uses `profile` and `retention`.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Explain findings in the profile `language`.

## 2. Get the export and the transcript

Three things are needed:

1. **The retention data.** In YouTube Studio, open the video's analytics, find
   the audience retention chart (usually on the Engagement tab), open its full
   view and look for an export or download option, choosing CSV. Studio menus
   change, so if they cannot find it, ask them to describe what they see.
2. **The video length** in seconds (the export usually gives positions as a
   percentage of the video, so the length turns them into times).
3. **The transcript** of the uploaded version (`.srt`, `.vtt` or Whisper `.json`),
   so each drop shows what was being said.

## 3. Run the reading

```bash
python3 ../crew/bin/crew.py retention retention.csv --duration 612 --transcript final.srt
```

Always pass `--duration`. Without it, percentage positions are read as seconds
and the opening figure is wrong. If it says it could not read enough points,
show which columns it used and ask for the raw export, unedited.

## 4. Explain the four patterns

Show the tool output, then explain each part that appeared, in plain words:

- **Opening drop** (`OPENING DROP ... at 0:30`): viewers who left in the first 30
  seconds. Usually the title or thumbnail promised something the opening did not
  confirm fast enough, or the video warmed up before getting to it.
- **Sharp drops** (single steep drops): one moment that pushed people out. Read the
  `you were saying` line. Common causes: a sponsor read, a tangent, a "before we
  start" detour, or a line that sounded like the ending.
- **Steady fade** (points lost steadily through the middle): no single problem, just
  too little renewal. The script needs re-hooks or tighter sections.
- **Rewatch spikes**: people went back. Either something worth seeing twice (a
  reveal, a result, a fast demo) or something confusing. Watch that moment and say which.

Compare only with the creator's own other videos. If they have more exports,
run each and compare the opening drop; never quote "good retention" benchmarks
you cannot source.

## 5. The fix order

Follow the order the tool prints, and make each fix concrete:

1. **Opening drop first**, because it caps everything after it. Rewrite the first
   30 seconds so it confirms the title's promise in the first sentence.
2. **The biggest sharp drop next**: name the exact line and what to do instead (cut
   it, move it later, or turn it into a teaser).
3. **The steady fade last**: where to add re-hooks, which section to shorten.

These fixes apply to the next video; a published video can only be trimmed in
Studio's editor, which is worth it only for a clear sharp drop such as a dead sponsor
segment.

## 6. Hand it over

```
RETENTION READ
opening drop   NN points lost by 0:30
end         NN% still watching
sharp drops N, biggest at MM:SS ("what was said")
fade        N.N points per 10 samples
rewatch     MM:SS (why)
fix first   one sentence
next        youtube-script with these fixes built in
```

Ask: **"Want me to rewrite the opening of your next script with this fix?"**

Nothing is logged here: this is a diagnosis. The rewritten script is logged by
`youtube-script` when it is approved.

## Never

- run the reading without `--duration`
- blame a drop on a cause the transcript does not support
- quote industry retention averages or invent a target number
- tell them to delete or re-upload a video over one weak curve
