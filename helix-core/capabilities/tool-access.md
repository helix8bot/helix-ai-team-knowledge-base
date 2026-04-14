# TOOLS.md - Local Notes

Environment-specific config. Skills define how; this defines where.

### Shotstack Video API

- **API Key**: Use `SHOTSTACK_API_KEY` from the OpenClaw env block (`openclaw.json`)
- **Production**: POST https://api.shotstack.io/edit/v1/render (works ✅)
- **Stage**: POST https://api.shotstack.io/edit/stage/render (key rejected as of 2026-03-09)
- **Status**: GET https://api.shotstack.io/edit/v1/render/{id}
- **Script**: `/scripts/generate-vsl-video.sh <audio_url> <script.md> <output.mp4> [--stage]`
- **Pipeline**: VSL Script → ElevenLabs Audio → Shotstack Video → Google Drive
- **Note**: Stage endpoint returns 403 with current key; using production (costs render credits)
