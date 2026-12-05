# Monipix GIF Maker — Specialized Workflows

## 1. Product Demo & Screen-Recording Walkthrough GIF

Use when turning a UI recording, feature demo, or documentation clip into an auto-playing GIF for GitHub READMEs, docs, or release notes.

1. **Import first**: Call `upload_source_video` with the attached recording or public HTTPS URL.
2. **Recommended parameters**:
   - `start_sec`: start right when the action begins (skip idle cursor pauses).
   - `duration_sec`: `4`–`10` seconds (keep under the `30`s hard limit).
   - `fps`: `12`–`15` for smooth UI transitions without bloated file size.
   - `width`: `640`–`720` px so UI labels remain legible.
3. **Track job safely**: Respect `pollAfterSeconds` before calling `get_gif_job_status` and stop at `present_output` or `retry_new_request`.

## 2. Lightweight Reaction & Chat GIF

Use when sharing a quick clip in Slack, Discord, or messaging apps where small file size matters most.

1. Call `upload_source_video`.
2. Call `create_gif` with `duration_sec: 3`–`5`, `fps: 8`–`10`, and `width: 320`–`400`.
3. Deliver the finished `.gif` URL and inline preview once `nextAction` is `present_output`.

## 3. Smooth High-Motion Highlight Loop

- Use `fps: 15`–`20` and `width: 480`–`600` for short (`3`–`6s`) product reveals or motion clips.
- If the user asks for a clip longer than 30 seconds, explain the 30-second GIF cap and help select the best sub-segment.
- **Negative routing**: Do not use this plugin for MP3 audio extraction, MP4 compression, or trimming MP4 clips.
