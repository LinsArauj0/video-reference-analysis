# Contributing

Thanks for helping. This project is deliberately small, so the bar for new things is high.

## Scope
- FFmpeg, ffprobe and the Python standard library only. No new dependencies, services, APIs, downloaders or build tooling.
- The skill analyses a local file. It does not download videos, transcribe speech or call hosted models.
- Metrics stay descriptive. A change must not turn a metric into a ranking or infer the format of a video from numbers.
- Docs for the agent (`SKILL.md`, `references/`) stay short. They are loaded into a context window, so every line has a token cost.

## Reporting issues
Open an issue with the command you ran, your FFmpeg and Python versions, your OS, and the `evidence.md` header lines. Do not attach videos, frames or transcripts that you do not own.

## Pull requests
1. Keep one change per PR and explain the problem it solves.
2. Run the smoke test below and paste the result.
3. Update `README.md` if behaviour or limits change.
4. Do not add third-party media, other people's transcripts, personal paths or real channel names. For examples, generate a clip with FFmpeg (see below).

By contributing you agree that your contribution is licensed under the MIT License in `LICENSE`.

## Smoke test
Needs `ffmpeg` and `ffprobe` on PATH. It generates a synthetic 20 s clip, so no media is required.

```bash
ffmpeg -y -f lavfi -i "testsrc2=size=360x640:rate=30:duration=20" -f lavfi -i "sine=frequency=440:duration=20" -shortest -pix_fmt yuv420p /tmp/vra-test.mp4
python -I scripts/extract_evidence.py /tmp/vra-test.mp4 --out /tmp/vra-out --format story
```

Expected: `evidence.md`, `sheetA.jpg` and `sheetB.jpg` in the output folder, and an `evidence.md` whose second line starts `Format: story (explicit --format)`. Run it again with `--out /tmp/vra-out2` and no `--format`, and that line must start `Format: UNCONFIRMED`. Running into an output folder that already has `evidence.md` or sheets must fail with a "Refusing to overwrite" error, and `python -I scripts/extract_evidence.py README.md --out /tmp/vra-out3` must fail with "Not a readable video file".
