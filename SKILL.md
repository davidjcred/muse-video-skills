---
name: video-edit
description: "Turn raw 9:16 talking-head clips into a finished, premium Instagram Reel with Muse: pick the cleanest take of every line across clips, cut dead air, punch in from 4K, cut the speaker out of the background for words behind the head, apply one of three designed looks (bold kinetic words, cool girl, cool dude), build animated UI inserts with parallel Muse subagents, add subtle sound design, and check every cut frame by frame inside the Reels safe zone. Use when the user says edit these clips, I dropped clips, cut this into a reel, make this reel look fire, or asks for a talking-head Reel edit."
---

# Video Edit — a Muse skill

Raw clips in, finished Reel out. The user never opens an editor: they review a phone copy in chat and give
notes; every round is a re-render (about two minutes on a fast machine, longer on Muse's CPU-only computer —
say so honestly and run long steps in the background).

This is the Muse version of the original Claude Code skill by @tenfoldmarc
(https://github.com/tenfoldmarc/video-edit-skill). The editing workflow, looks, scripts and references are
his; the Muse changes are the skill location, how the user triggers it (plain chat, no slash command),
Muse subagents for parallel inserts, Muse connectors / Secure Vault instead of Claude MCP, and delivering
the finished MP4 in chat.

Read before building: `references/looks.md` (the three looks, exact values), `references/layout.md` (safe
zone, placement, behind-head formula), `references/gotchas.md` (every trap already hit once). Read
`references/overlays.md` when the script calls for an animated insert.

Muse's computer is Linux. `scripts/setup.py` detects the machine at the start of every run and every command
below comes from that record, so never guess paths or shells: see "This machine" right after Step 0.

## Step 0: First-time setup (runs once)

`SK` is this skill's folder (the one holding this SKILL.md), as a full path. In Muse that is usually
`~/workspace/custom-skills/video-edit`.

Look for `SK/config.json`.

**If it exists:** load it (name, Instagram handle, default look, folders), run the setup script exactly as in
step 3 below (a few seconds: it only checks, and repairs the environment after an update), read "This
machine", and go to Step 1 once it prints READY.

**If it does not exist:**
1. Say: "Welcome to video-edit! Let's get you set up. This takes about 2 minutes and only happens once."
   First check Muse memory / USER.md — if the user's name and Instagram handle are already known, confirm
   them instead of asking from scratch.
2. Ask, in one message, only what is still missing:
   - Your name (used on your Instagram profile insert)
   - Your Instagram handle (for your profile insert and to pull your reels for the orbit effect)
   - Default look: **bold** (kinetic words behind your head), **cool girl** (warm, yellow serif italic, your
     reels orbiting you) or **cool dude** (dark editorial, tracked caps + serif). Offer bold if they are unsure.
   - Where raw clips usually land (in Muse: files the user uploads in chat, default
     `~/workspace/user/media_library`) and where projects should live (default `~/workspace/video-edits`)
3. Run the setup script with whichever Python the machine has. Try these in order until one prints STATUS
   lines: `python3 "SK/scripts/setup.py"`, then `python "SK/scripts/setup.py"`.
   Then read the STATUS lines:
   - ffmpeg / node / python venv MISSING: the line ends with the exact fix for THIS machine. On Muse's
     computer, fix what you can yourself (venv, downloads) and only hand the user a step that is genuinely
     theirs. Stop until the script prints READY.
   - The script downloads the 6 sound effects and the template fonts itself. If it still reports them MISSING (offline), that is
     optional: the reel just has no SFX until they are added.
4. Optional, pulling the user's reels and profile stats automatically: use the Muse Instagram connector if
   it is connected. Apify is optional and only through a Muse custom connector, with the token entered
   through Secure Vault — never ask for a token in chat and never store one in `config.json`. Without either,
   ask the user to drop their reel files into the project instead.
5. Save `SK/config.json` (no secrets, ever):
   ```json
   {"name": "...", "instagram": "handle-without-@", "defaultLook": "bold",
    "clipsDir": "~/workspace/user/media_library", "projectsDir": "~/workspace/video-edits",
    "setupComplete": true, "setupDate": "YYYY-MM-DD"}
   ```
6. Say: "Setup complete! Editing your reel now..." and continue.

## This machine (read on every run)

Read `SK/.platform.json`, written by setup.py. It records the OS, the CPU and the exact commands for this
computer:
- `PY` = its `python` value: the skill's own Python (`.venv/bin/python` on Linux / Mac,
  `.venv/Scripts/python.exe` on Windows). Run EVERY Python script of this skill with it, never a bare
  `python3`.
- `HF` = `PY "SK/scripts/hf.py"`: starts the pinned HyperFrames (`npx --yes hyperframes@0.8.34 ...`) with
  the right Node. No `nvm use`, no `npx.cmd` trouble.
- `cutout`: `CoreML` (Apple Silicon) or `CPU` (Muse's Linux computer, Windows, Intel Macs: no GPU help, so
  the cutout step is the slow one; say so, run it in the background and keep building).

setup.py rewrites this file on every run (Step 0), so it is always current. File missing, or `PY` no longer
exists: setup did not run or did not reach READY; run it as in Step 0.3 and follow its fix.

One command style that works everywhere:
- Full paths in double quotes with forward slashes: `"PY" "SK/scripts/ingest.py" "<project>"`.
- One command per call. No `&&`, no `VAR=1 command`, no `~` inside arguments, no `source`.
- `ffmpeg` and `ffprobe` are on PATH (setup checks it), so one-off ffmpeg commands are the same everywhere.

## Hard rules
1. Everything inside the Reels safe zone: top 220, bottom 450 (nothing below y 1470), sides 35, right 100
   from y 1155.
2. Never cover the face with text or cards. Behind-head words show at least ~70% of each letter.
3. Captions say what was actually said: fix Whisper's mishearings of names and keywords ("Muse" often comes
   out as "muse"/"news", "skill" as "scale"). No em dashes in on-screen text.
4. Sound effects subtle (template `SFX_GAIN = 0.75` of the base volumes), never louder than the voice.
5. Credit other creators on screen (@handle) whenever their reels appear. Real numbers on the user's own
   profile; anything else (commenters, chat history) is a generic placeholder, never a real person, never
   fabricated proof.
6. Prove cuts from the final render, not from snapshots.
7. Never delete the user's files. Originals are read, never modified.
8. Never publish the reel without the user's approval of the exact media and caption. Deliver the MP4 in
   chat first.

## Workflow

### 1. Intake
- Clips: the files the user names or uploads in chat, else the newest video files in `clipsDir`. Create
  `<projectsDir>/<short-slug>/`.
- Reference links (IG reels, Pinterest pins) for a style: look at frames before designing anything (see
  overlays.md for how to fetch them; use the Muse browser / Instagram connector, not logged-out scraping).

### 2. Ingest
```bash
PY SK/scripts/ingest.py <project> <clips or folder> [--newest 5]
```
Look at `work/sheets.jpg` (setups and angles) and read `transcript.txt` (per-clip lines, words with times,
speech map).

### 3. Pick takes -> `<project>/edl.json`
- Rebuild the script from the takes: people repeat a line until it lands. Use the LAST complete clean take
  unless the user says otherwise ("the better section starts at 0:47" means one continuous take from there).
- In/out points from the speech map: start ~0.05-0.07s before the first word, end at the silence start after
  the last word. Kill dead air between sections; confirm short pauses with silencedetect before trimming
  (Whisper can invent a leading word at a cut).
- Two segments in a row from the same angle: punch one in (zoom 1.3-1.9 from the 4K original, cx/cy on the
  chest).
- Unsure words (keyword, CTA trigger): re-transcribe that snippet with medium.en and a prompt containing
  the names.
- Format: `[{"id": "hook", "clip": "c1", "in": 12.66, "out": 15.72, "zoom": 1.0, "cx": 0.5, "cy": 0.5, "line": "..."}]`
- Post the EDL to the user as a short table (line, clip, look per section) and keep going; do not wait.

### 4. Assemble, transcribe, cut out
```bash
PY SK/scripts/assemble.py <project>                 # aroll.mp4 clean 30fps CFR + segments.json with exact frames
PY SK/scripts/transcribe_cut.py <project> "<names and keywords in the script>"
PY SK/scripts/cutout.py <project>                   # run in background; asserts cutout frames == aroll frames
PY SK/scripts/headpos.py <project>                  # after the cutout: head/body position per segment
```
One cutout at a time (about 1.5 GB of RAM). It prints a progress line every 30 seconds. On Muse's
CPU-only computer this is the slow step: run it in the background, keep building, and give the user short
status updates with counts instead of going quiet.

### 5. Inserts in parallel (as soon as the EDL is locked)
For each animated insert the script calls for (an app on screen, the profile follow on the CTA, a file
scroll), spawn a Muse subagent in the background with the brief template in `references/overlays.md`:
fixed size, fixed duration, beats locked to the word times, transparent webm out. Keep building the main
edit while they work. The `claude-desktop` overlay example is an upstream example recreation; for Muse
reels build the equivalent Muse chat insert instead.

### 6. Build
Copy `SK/assets/template/` into the project (build.py, hyperframes.json, package.json, assets/fonts,
assets/sfx), then adapt build.py. It is the finished build of a real reel from the original skill: keep the
machinery, rewrite the content (its docstring lists which is which).
- Which look where: `defaultLook` for the whole reel; a line that names a look switches its section.
- Orbit and profile grid use the user's own reels (overlays.md: Muse Instagram connector, or files they
  drop into `assets/reels/`).
- Iterate from the project folder: `HF lint` (0 errors), then `PY build.py --safe`, then
  `HF snapshot --at <10-20 moments> --no-end --describe false`. Read the contact sheets, fix layout,
  readability and safe zone.
- Respect the user's standing graphics rules when they exist in Muse memory (for example minimalist
  graphics, brand colours and fonts) unless the user names a look for this reel.

### 7. Render and QA
```bash
PY build.py           # without --safe
HF render -o renders/<slug>-vN.mp4 --quality high
PY SK/scripts/check_cuts.py <project> renders/<slug>-vN.mp4 --phone
```
Look at `work/cut_check.jpg`: every after-cut frame shows the new shot cleanly. Check audio peaks
(`volumedetect`, max around -2 to -5 dB), the silence at section joins, and that the audio stream duration
matches the video and the voice runs to the end. Verify resolution, frame rate and duration with ffprobe
before labelling them.

### 8. Deliver
Send the phone copy (720p) as an attachment in chat, with the full-quality render linked as a file.
Report in plain terms what changed and anything that needs the user's call. Keep every version in
`renders/`; back up `assets/` + `segments.json` to `work/vN/` before re-assembling. Publish only after the
user approves the exact media and caption.

## Defaults that came out of real feedback (do not re-litigate)
- Change the grade and captions to create a look; do not replace the background with an AI-generated room.
- No film grain. Dark is fine, but keep the subject lit and skin from going red.
- Lead-in captions centred in front of the speaker read better than lines pinned to the left edge.
- Words behind the head are the signature move, but only when readable.

---
Original skill built by [@tenfoldmarc](https://instagram.com/tenfoldmarc) —
https://github.com/tenfoldmarc/video-edit-skill. Muse version adapted for Muse AI: same editing
workflow, Muse skill format, subagents, connectors and in-chat delivery.
