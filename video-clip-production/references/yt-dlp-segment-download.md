# yt-dlp Segment Download — verified command matrix

## Working command (empirically verified)
```
ytdlp URL \
  --extractor-args youtube:player_client=mweb \
  -f 18 \
  --download-sections "*HH:MM:SS-HH:MM:SS" \
  -o clipNN.mp4 \
  --retries 5 --fragment-retries 5 --socket-timeout 30
```

## Client → outcome table (this session)
| Client | Result |
|--------|--------|
| mweb | DOWNLOADS — format 18 available, section downloads work |
| tv | DRM-protected, images only |
| web_safari | Images only |
| ios | Images only |
| android | Images only |
| web_embedded | Times out |
| web (default) | Formats have no URL (SABR-only)

## Format notes
- Format 18 = progressive mp4 640x360 h264+aac (pre-merged, no merge step).
- `--download-sections` seeks directly — never downloads the full video.

## Pitfalls
- `--timeout` does not exist in yt-dlp → use `--socket-timeout N`.
- googlevideo.com connections are intermittently refused → pass `--retries` + `--fragment-retries`.
- A clip may come back shorter than requested (chunk boundary) → widen range and re-download.
- Live-stream archives (`/live/<id>`) download fine via format 18 + `--download-sections`.

## What failed (do not repeat)
- Formats 136/135/134/133/160 (video-only): refused by googlevideo.com.
- Format 251 (audio-only m3u8): timed out.
- Browser playback: video readyState 0, never loads data.
- Invidious/Piped instances: mostly down or "Could not get any stream."
