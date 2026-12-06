# Notice and attribution

`video-reference-analysis` is released under the MIT License (see `LICENSE`).

## Origin
The extractor (`scripts/extract_evidence.py`), the skill instructions and the reference documents were written for this project. They call FFmpeg and ffprobe as external programs and use only the Python standard library.

The idea of analysing reference videos before producing your own was prompted by a read-only look at the public project [Hypit](https://github.com/hypit-ai/hypit) (Hypit.AI). That project was not installed or run, and none of its source code, prompts, documentation text, assets or data are included here. This is an acknowledgement of where the idea came from, not a derivative work.

## AI-assisted development
The code and documentation were developed with the assistance of an AI coding assistant (Claude, via Claude Code), under the direction and review of the maintainer. The maintainer is the copyright holder named in `LICENSE`. Whether and how copyright applies to AI-assisted work varies by jurisdiction.

## Why MIT is used
Hypit is published under a modified Apache License 2.0 with extra conditions: no multi-tenant or hosted offering, no commercial redistribution of Hypit or derivative works, derivative works must carry the same license, and its name, logo and copyright notices must be kept. Those terms would conflict with MIT if this project contained or derived from Hypit material. It does not.

Originality check, 2026-12-06: every text file in the public `main` branch of Hypit (1,471 files) was compared in memory with the final release files, using 8-word shingles and identical lines of 30 or more characters. The only overlap was a standard `ffprobe` query (`-show_entries format=duration:stream=codec_type,width,height,r_frame_rate`), which is made of ffprobe's own option and field names, sits in a different language and structure, and is the obvious way to read those values. Nothing was downloaded to disk. The check is automated and is not a legal opinion; if you have doubts, ask a lawyer.

## Tools used, not distributed
- [FFmpeg](https://ffmpeg.org/) and ffprobe: run as separate programs from your PATH. Their license depends on the build you install; nothing from FFmpeg is bundled here.
- [Python](https://www.python.org/): standard library only.

## Formats followed
The folder layout (`SKILL.md`, optional `scripts/`, `references/` and `agents/openai.yaml`) follows the public skill conventions of Claude Code and Codex.

## Trademarks
Claude, Claude Code, Anthropic, OpenAI, Codex, FFmpeg and Hypit belong to their respective owners. This project is independent and not affiliated with or endorsed by them.
