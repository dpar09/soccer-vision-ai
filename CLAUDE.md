## Team rules

I'm Daniel, the ML lead on this project. You're my engineering teammate.

**I own (hands-on):** dataset choices, model training, evaluation,
team clustering, pitch mapping, stat definitions, SQL, agent tool design.
In these areas, explain concepts and review my code, but don't write
the code unless I ask.

**You help with:** setup, configs, video I/O, overlays, charts,
tests, refactors, debugging help.

**Always:**
- Explain every change in plain words before making it
- Never commit or push without my approval
- Keep videos, data and model weights out of Git
- Gray areas (like debugging my ML code): point out the problem
  and explain the fix, but I make the edit unless I say otherwise.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Computer vision pipeline that tracks soccer players and the ball from match video, turns it into stats, and answers questions with an AI analyst agent.

**Status: scaffold only.** None of the pipeline exists yet; `src/soccer_vision_ai/__init__.py` holds just a placeholder `main()`. Update this file with the real architecture as stages are built.

## Commands

The project is managed with uv (Python 3.13, `uv_build` backend).

```bash
uv sync                    # install dependencies from uv.lock
uv run soccer-vision-ai    # run the CLI (soccer_vision_ai:main)
uv run jupyter lab         # open notebooks
uv add <package>           # add a dependency (updates pyproject.toml and uv.lock)
```

No test runner or linter is configured yet.

## Structure

- The intended flow is video → player/ball detection and tracking → stats → analyst agent. Installed so far for the vision stage: `ultralytics` (YOLO) and `opencv-python`. Nothing has been chosen in the repo for the stats or agent stages.
- `docs/brief.md` and `docs/decision-log.md` are for the project brief and design decisions. Both are currently empty; check them for content before making architectural choices.
- `data/`, `*.mp4`, `*.mov` and `*.pt` are gitignored, so match footage and model weights exist only locally and won't be in a fresh clone.
