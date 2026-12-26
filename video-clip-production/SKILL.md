---
name: video-clip-production
description: Clip video segments, add captions, compile deliverable.
version: 1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags:
      - youtube
      - video-editing
      - ffmpeg
      - yt-dlp
      - captions
      - clip-compilation
    related_skills: []
---

# Video Clip Production

Extract short clips from a long source video (usually YouTube), add burned-in captions, and compile them into one deliverable. Covers segment download via yt-dlp, per-clip SRT captioning, ffmpeg burn-in, concat compile, and verification.

## When to use
- User asks to clip the funny/notable parts of a stream or video and add captions.
- User wants a highlight reel of specific timestamps from a YouTube video (common: 10-20s clips).
- Any task of the shape: source video → select segments → caption → compile.

## Workflow

### 1. Identify source and pick segments
- Get the video ID from the URL: `live/<id>` for stream archives, `watch?v=<id>` for VODs.
- Extract the transcript to find funny moments: `web_extract` on the YouTube URL returns the full transcript — save it, read it, pick segments with start/end timestamps in seconds.
- Confirm each clip is within the user's duration window (commonly 10-20s) before downloading.

### 2. Download specific segments (yt-dlp)
**Pitfall that costs the most time:** YouTube's default player clients (`web`, `tv`, `ios`, `android`, `web_safari`) often return formats with **no URL** (the SABR-only streaming experiment) or skip formats as DRM, so downloads fail. The **`mweb` client** was the one that produced a downloadable progressive format (18: mp4 640x360 h264+aac). Check it first:
```
yt-dlp URL --extractor-args youtube:player_client=mweb --list-formats
```
If `18 mp4 640x360` is present, use it.

Download only the segment, never the whole video:
```
yt-dlp URL \
  --extractor-args youtube:player_client=mweb \
  -f 18 \
  --download-sections "*HH:MM:SS-HH:MM:SS" \
  -o clipNN.mp4 \
  --retries 5 --fragment-retries 5 --socket-timeout 30
```
- `--download-sections "*START-END"` seeks directly to the range — fast even on a 5-hour video.
- Format 18 is a single progressive mp4 (video+audio muxed) — no merge step needed.
- `--retries`/`--fragment-retries` ride out flaky googlevideo.com connections (the refusal is intermittent; retries often get through).

### 3. Verify clip duration
```
ffprobe -v quiet -print_format json -show_format clipNN.mp4
```
Check `format.duration` is within the user's window. If a clip comes back SHORTER than requested (e.g. 5s instead of 10s — the section was clipped at a chunk boundary), widen the range and re-download.

### 4. Create per-clip SRT captions
Each clip gets its OWN SRT with timestamps RELATIVE to the clip (starting at 0:00:00,000), because the subtitles filter reads from the clip's own timeline:
```
1
0:00:00,000 --> 0:00:04,000
First caption line

2
0:00:04,000 --> 0:00:09,000
Second caption line
```
Keep each caption short (one line, ~30 chars) so it stays readable at 640x360.

### 5. Burn captions in (ffmpeg subtitles filter)
```
ffmpeg -y -i clipNN.mp4 \
  -vf "subtitles=clipNN.srt:force_style='FontSize=18,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=1,Outline=2,Shadow=0,MarginV=20'" \
  -c:v libx264 -crf 23 -preset fast \
  -c:a copy \
  clipNN_captioned.mp4
```
- White text + black outline (`OutlineColour=&H00000000`, `BorderStyle=1`, `Outline=2`) reads against any background.
- `MarginV=20` keeps it off the bottom edge; FontSize ~18 suits 640x360 (scale up for higher res).

### 6. Compile all clips into one video
All clips share the same codec/format (same source), so use the concat demuxer:
```
# concat_list.txt
file 'clip01_captioned.mp4'
file 'clip02_captioned.mp4'
...
```
```
ffmpeg -y -f concat -safe 0 -i concat_list.txt -c copy final_video.mp4
```

### 7. Verify the deliverable
- `ffprobe` the final: confirm duration ≈ sum of clips, codec h264/aac.
- Extract a frame at a caption time and `vision_analyze` it to confirm the caption is visible and readable:
```
ffmpeg -y -ss 2 -i clipNN_captioned.mp4 -frames:v 1 -q:v 2 verify.png
```

## Pitfalls
- `--timeout` is NOT a yt-dlp option — use `--socket-timeout N`. (Real error this session; `--timeout` aborts with "no such option".)
- YouTube skips formats as DRM or missing-URL on several clients — `mweb` was the reliable client for producing a downloadable URL.
- googlevideo.com connections are intermittently refused → always pass `--retries` + `--fragment-retries`, and prefer `--download-sections` so a partial failure never wastes a full multi-hour download.
- Live-stream archives (`/live/<id>`) download fine as VODs via format 18 + `--download-sections`; do not believe a client that reports "only images are available."
- SRT timestamps for a clip must be relative to the clip (start at 0), not the source video's absolute time.

## References
- `references/yt-dlp-segment-download.md` — verified command matrix and the client/format decision table.
