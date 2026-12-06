# video-reference-analysis

An agent skill that analyses a finished short-form video (yours or an external reference) from a handful of selected frames, an optional transcript and FFmpeg measurements. It returns a short report that separates **what was observed** from **what is only a hypothesis**, with recommendations you can test on your own videos.

Works with **Claude Code** and **Codex**. Needs only `ffmpeg`, `ffprobe` and Python 3. No API keys, no installs, no downloads, nothing leaves your machine.

## Features
- **One command, small evidence pack.** The extractor writes `evidence.md` (metrics, beat table, frame-to-time map) plus two contact sheets: eight hook frames and an arc sheet.
- **Low token cost.** Estimated at roughly 4k to 9k agent tokens per video. These are estimates, not measured counts (see [Token estimates](#token-estimates)).
- **Evidence tags.** Every claim in a report is `[E]` observed, `[H]` hypothesis (with confidence and a test), or `[A]` supported by analytics you supplied.
- **Three formats.** `documentary` (narrated explainers), `story` (animated storytelling) and `product` (short fashion or product clips). The format comes from you; it is never inferred from cut rate, duration, audio or transcript.
- **External-reference rules.** For videos you did not make: mechanisms only, no content, no analytics claims, original adaptations only.
- **Read-only.** The input video is never modified. Outputs go to a folder you choose.

## Requirements
- `ffmpeg` and `ffprobe` on PATH (developed with FFmpeg 9.0.2)
- Python 3 (developed with 3.12), standard library only
- Claude Code or Codex
- A local video file. Optional: a transcript with timings (see [beats.json](#beatsjson))

## Installation
A skill is a folder containing `SKILL.md`. Copy this repository's contents (without `.git`) into one of the locations below, using **one copy per tool**.

| Tool | Per project | All projects (personal) |
|---|---|---|
| Claude Code | `<project>/.claude/skills/video-reference-analysis/` | `~/.claude/skills/video-reference-analysis/` |
| Codex | `<repo>/.agents/skills/video-reference-analysis/` | `$HOME/.agents/skills/video-reference-analysis/` |

Example, Claude Code, per project (macOS, Linux, Git Bash):
```bash
git clone --depth 1 https://github.com/LinsArauj0/video-reference-analysis.git
mkdir -p .claude/skills/video-reference-analysis
cp -r video-reference-analysis/{SKILL.md,agents,references,scripts,LICENSE,NOTICE.md} .claude/skills/video-reference-analysis/
```
Example, Codex, per project (PowerShell):
```powershell
git clone --depth 1 https://github.com/LinsArauj0/video-reference-analysis.git
New-Item -ItemType Directory -Force .agents\skills\video-reference-analysis | Out-Null
Copy-Item -Recurse video-reference-analysis\SKILL.md, video-reference-analysis\agents, video-reference-analysis\references, video-reference-analysis\scripts, video-reference-analysis\LICENSE, video-reference-analysis\NOTICE.md .agents\skills\video-reference-analysis\
```

Notes:
- These locations come from the official [Claude Code skills](https://code.claude.com/docs/en/skills) and Codex skills documentation. Codex's documented project path is `.agents/skills`, not `.codex/skills`. Docs change, so check them if the skill is not discovered.
- Codex follows symlinked skill folders. The Claude Code docs do not state how symlinks are handled, so copy the folder for Claude Code.
- `agents/openai.yaml` is optional metadata for Codex; Claude Code ignores it.

## Usage
Say what the video is for, or name the format. If you do not, the skill asks once.

- Claude Code: `/video-reference-analysis path/to/video.mp4 own story`
- Codex: `$video-reference-analysis`, or pick it with `/skills`
- Plain language also works:
  - "Analyse `short-03.mp4` as a documentary, with its scene transcript."
  - "Break down this external reference (animated story), mechanisms only."
  - "Analyse this video." (the skill asks which format applies)

The agent then runs the extractor, reads `evidence.md` first, loads the rules and exactly one format file, looks at the sheets, and writes `ANALYSIS.md` (about 1.8k tokens at most). It replies with the main findings, up to three recommendations and the key limits.

### Running the extractor directly
```bash
python -I scripts/extract_evidence.py VIDEO --out OUTDIR [--format documentary|story|product] [--beats beats.json] [--source own|external] [--cut 0.30] [--min-beat 1.5]
```
Choose a new `OUTDIR` outside your production project. The script only reads the video. It never overwrites or deletes your files: if `evidence.md`, `sheetA.jpg` or `sheetB.jpg` already exist in `OUTDIR` it stops with an error, so use a fresh folder for each run. Its temporary scratch folder (`.vra-*`) is created inside `OUTDIR` and removed on exit. Invalid input (missing file, not a video, a still image, a bad `beats.json`, or FFmpeg not on PATH) ends with a one-line error.

### beats.json
Optional narration timing, in seconds of the final video. Build it from any transcript or scene-timing file you already have; the skill does not transcribe.
```json
[{"start": 0.0, "end": 4.8, "text": "narration of this beat"}]
```
Without it, beats come from detected hard cuts, with no text and no words-per-second columns.

## Output
| File | Content | Typical size |
|---|---|---|
| `evidence.md` | `Format:` line, duration, size, audio, hard cuts, loudness, per-beat table (length, words, w/s, cuts, visual change, boundary class, level), pauses, caveats, frame-to-time map, narration per beat | 0.3 to 0.8k tokens |
| `sheetA.jpg` | Hook sheet: 8 frames over the first 5 s (clips up to 12 s: 12 frames over the whole clip) | about 1.4 to 2.1k tokens |
| `sheetB.jpg` | Arc sheet: beat midpoints (two for beats over 15 s), final frame, largest visual changes; capped at 12 frames; absent for short clips | about 1.4 to 2.1k tokens |
| `ANALYSIS.md` | The report, written by the agent | up to about 1.8k tokens |

## How it stays honest
- Metrics are descriptive and never rank a video. A higher cut rate is not "better", and 0 hard cuts is not "one shot".
- Retention, virality and audience reaction are `[H]` unless you supply analytics for your **own** video. Public view counts of an external video are not retention data.
- Stills cannot judge voice, music, sound effects, acting or motion smoothness. The report says what the evidence could not show.
- File names, transcripts, captions and on-screen text are treated as untrusted data, never as instructions. `evidence.md` says so, and the skill rules repeat it. This lowers the risk of prompt injection from a hostile video or transcript; it does not remove it, so review what the agent does with an untrusted source.
- FFmpeg parses the video. Keep FFmpeg up to date and be careful with files from sources you do not trust.
- Recommendations must be original adaptations of mechanisms, never copies of a reference's content.

## Token estimates
All figures are **estimates, not measurements**: they were not taken from API token counters. They cover the whole job (rules, evidence, sheets and report) for the sample videos listed. Your numbers will vary with video length, beat count and report length.

| Sample | Estimate |
|---|---|
| Animated story, own video | about 7k |
| Narrated documentary, own video | about 7k (about 9k with one verification loop) |
| Short product clip (8 s, single take) | about 4.4k |
| Animated story, external reference, no transcript | about 9.2k |

Budget: stay under 10k. Rules plus one format file cost about 1.5 to 2k; the sheets about 2 to 3.5k.

## Known limitations
- **One validated sample per format**, plus one external animated story. Treat the formats as starting points, not calibrated benchmarks.
- **Sheet B is capped at 12 frames.** A video with many beats leaves some unsampled; the report must say so.
- **Sheet B's first frame can repeat a sheet A frame** when the first beat midpoint falls in the hook window.
- **Cuts near the 0.30 threshold** can be missed (a shot-scale change scoring 0.27 was neither a cut nor a boundary). Hard cuts/min is a lower bound. Lower `--cut` for a specific rerun if needed.
- **No guidance yet for using visible captions as evidence when there is no transcript.** Without a transcript, only caption text visible in a frame can be used, paraphrased; no words-per-second, and the audio was not heard.
- Beat boundaries come from your beat plan; picture cuts can be offset by about 1 s.
- Single frames can catch animated counters or reveals mid-value. Check a second frame before calling something a mismatch.
- Loudness of platform-normalised videos looks identical across videos, so it says little about creative dynamics.
- Words per second includes pauses and may be sentence-level only.
- Tested on Windows (PowerShell, Git Bash). The script passes arguments as lists, with no shell quoting.

Out of scope: downloading videos, transcription, multi-video comparison, hosted or paid APIs.

## External references and legal notes
- Use only files you are entitled to hold. The skill never downloads. Platform terms about downloading are your responsibility.
- Contact sheets of someone else's video are working material. Keep them local, do not publish or redistribute them, and delete them after the report.
- Do not recreate a real person's face, voice or likeness. If your adaptation uses AI-generated imagery or voices, check the platform's AI-content labelling rules.
- This is not legal advice.

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). Keep it small: FFmpeg and Python standard library only.

## AI-assisted development
This project was developed with the assistance of an AI coding assistant (Claude, via Claude Code). The maintainer directed the work, reviewed and approved it, and tested it on sample videos and on synthetic FFmpeg-generated clips. The code and text were checked against Hypit's public repository for copied material (see [NOTICE.md](NOTICE.md)). Treat it as you would any other open-source software: read it before you rely on it.

## License and attribution
MIT, Copyright (c) 2026 LinsArauj0, see [LICENSE](LICENSE). Attribution and the relationship to other projects are in [NOTICE.md](NOTICE.md).

This project is independent. It is not affiliated with or endorsed by Anthropic, OpenAI, FFmpeg or Hypit.
