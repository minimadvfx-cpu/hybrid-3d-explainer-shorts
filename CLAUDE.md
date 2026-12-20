# Hybrid 3D Explainer Shorts

This repo is a skill for making 9:16 3D explainer Shorts. Follow `SKILL.md` (repo root); `<skill_dir>` = repo root.

- Cloud (Linux, no GPU): render with `--engine cycles`, run Blender scripts through the pip `bpy` module (`python3 script.py ...`), and pass narration as `--beat-wavs`.
- Run `bash scripts/check_env.sh` first in a new session.
- Keep per-video files in `out/<video_name>/`; renders, WAVs and MP4s are git-ignored.
