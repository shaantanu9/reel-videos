# reel-videos

Updated: 2026-12-18
What it is for: the published video files for [reel-library](https://github.com/shaantanu9/reel-library), which
says which channel and account each video goes to, with which caption, and when.

- Videos are **release assets**, one release per channel (tag = channel id):
  `https://github.com/shaantanu9/reel-videos/releases/download/<channel>/<video_id>.mp4`
- [`index.json`](index.json) lists every video: channel, title, url, sha256, bytes, duration.
- Always check the sha256 after downloading; `reel-library`'s `fetch` does this for you.

Videos are added only by `reel-library`'s `store` command, never by hand.
