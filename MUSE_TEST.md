# Muse test checklist

Run these in Muse after installing the skill in `~/workspace/custom-skills/video-edit/`.

- [ ] Skill search finds it: ask Muse to search skills for "video edit talking head reel" — `video-edit`
      should appear.
- [ ] Setup: `python3 ~/workspace/custom-skills/video-edit/scripts/setup.py` prints STATUS lines and
      READY (ffmpeg, Node 22+, Python venv with faster-whisper + Pillow, sound effects).
- [ ] Platform tests: `~/workspace/custom-skills/video-edit/.venv/bin/python
      ~/workspace/custom-skills/video-edit/tests/test_platform.py` passes.
- [ ] First edit: upload 3-5 vertical talking-head clips in chat and say "edit these clips into a reel".
      Muse asks/confirms name, Instagram handle and default look once, saves `config.json` (no secrets),
      shows the take table, and delivers a phone-copy MP4 in chat.
- [ ] QA: every cut checked frame by frame (`work/cut_check.jpg`), audio peaks around -2 to -5 dB, audio
      duration matches video, captions match what was said, nothing below the Reels safe zone.
- [ ] Notes round: give one note (caption size, pause, look change) and confirm only that changes.
- [ ] Publishing: nothing is published until you approve the exact media and caption.
