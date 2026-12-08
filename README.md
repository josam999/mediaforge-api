# DownloadForge engine

Small HTTP API behind the DownloadForge web app (https://josam999.github.io/DownloadForge/).
It reads a video link with yt-dlp, reports the real quality and audio options with
their real byte sizes, then prepares the file with ffmpeg and serves it.

- `GET /health` — liveness
- `GET /api/info?url=` — title, duration, thumbnail, video qualities, audio formats
- `POST /api/start` — `{"url": "...", "kind": "video|audio", "choice": "720|mp3-192|native"}`
- `GET /api/job/{id}` — progress
- `GET /api/file/{id}` — the finished file

Free hosting on Render: no account or key is needed by anyone using the site.
Files are temporary and deleted an hour after they are prepared.
