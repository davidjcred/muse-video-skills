# Muse Video Skills

### Video Edit — a Muse skill

Film your talking-head clips on your phone, send them to Muse in chat, and Muse turns them into a
finished Instagram Reel. It picks your best take of every line, cuts the dead air, cuts you out of the
background so words can sit behind your head, and applies a designed look with captions, motion graphics
and sound. You never open an editor: you watch the result in chat, say what you want changed, and it
re-renders.

This is the Muse version of the original Claude Code skill by
[@tenfoldmarc](https://www.instagram.com/tenfoldmarc):
https://github.com/tenfoldmarc/video-edit-skill

The editing workflow, looks, scripts and references are his. What changed for Muse:

- Muse skill format: `SKILL.md` + `skill.yaml`, installed in `~/workspace/custom-skills/video-edit/`
- No slash command: just ask Muse in plain chat ("edit these clips", "cut this into a reel")
- Animated inserts are built in parallel with Muse subagents
- Your reels/profile come through the Muse Instagram connector (Apify is optional, through a Muse
  custom connector with the token in Secure Vault — never in chat)
- The finished Reel is delivered as an MP4 in chat, phone copy first, and published only after you approve
  the exact media and caption

## What it does

1. Finds your clips, makes contact sheets and transcribes every take with word-level timing.
2. Rebuilds your script from your takes (repeat lines as many times as you want) and keeps the cleanest one
   of each, with zero dead air between sections.
3. Cuts the Reel straight from your original files, with sharp punch-ins from 4K for variety.
4. Cuts you out of the background, so big words can sit behind your head.
5. Applies one of three looks:
   - **Bold:** kinetic words around you, the big ones behind your head.
   - **Cool girl:** a warm grade with a yellow serif italic, and your own reels orbiting around you.
   - **Cool dude:** a dark editorial grade with tiny spaced capitals and big serif words.
6. Builds animated inserts in parallel with Muse subagents: an app on screen behind you, your Instagram
   profile getting followed on your call to action, a file scrolling.
7. Keeps everything inside the Instagram safe zone, checks every cut frame by frame, and hands you a
   phone-ready MP4 in chat.

## Requirements

- Muse (this skill renders video on Muse's computer, so it needs Muse's terminal, browser and
  subagents; a regular chat model without a computer can't run it)
- ffmpeg, Node.js 22 or newer, Python 3.10 or newer — Muse's computer already has these; on first run the
  skill checks the machine and sets up its own Python environment (about 2 minutes, once)
- Optional: Instagram connected in Muse, to pull your reels and profile stats automatically. Without it,
  drop your reel files into the project instead.

Honest speed note: the background cutout runs on CPU on Muse's computer (no GPU), so that step is slower
than on an Apple Silicon Mac. Muse runs it in the background and keeps building while it works.

## Install

Tell Muse:

```
Install this skill for me: <this repo URL>
```

Muse copies it into `~/workspace/custom-skills/video-edit/` and tells you when it's ready.

Manual install, in Muse's terminal:

```bash
git clone <this repo URL> ~/workspace/custom-skills/video-edit
```

## Usage

**Edit today's clips:**

```
Edit these clips into a reel — I just uploaded 5 clips
```

Muse finds them, shows you which take it picked for each line, and sends you the finished Reel.

**Name the look per section:**

```
Use the cool girl look when I say "the cool girl aesthetic", cool dude after that, bold everywhere else
```

**Give notes on a version:**

```
The captions feel too small, the grain is too much, and cut the pause before "or you can get"
```

It fixes exactly that and re-renders.

Tips for filming: shoot vertical in 4K if your phone allows (punch-ins stay sharp), keep the camera still
for each setup, and repeat a line until it feels right. The skill picks the best take.

## Updating

Tell Muse:

```
Update the video-edit skill from <this repo URL>
```

## Credits

Original skill by [@tenfoldmarc](https://instagram.com/tenfoldmarc) —
https://github.com/tenfoldmarc/video-edit-skill. Follow him for daily AI automation walkthroughs.

Built on [HyperFrames](https://github.com/heygen-com/hyperframes) (HTML-to-video rendering and background
removal) and [faster-whisper](https://github.com/SYSTRAN/faster-whisper). Fonts from Google Fonts (SIL Open
Font License, see `assets/template/assets/fonts/OFL.txt`). Sound effects from Pixabay and template fonts from Google Fonts, both downloaded on setup
(not redistributed as binaries in this repo).

The original repo has no licence file, so this Muse adaptation keeps the original author's credits
throughout and is shared for personal use with attribution. If you are the original author and want changes
or removal, open an issue.
