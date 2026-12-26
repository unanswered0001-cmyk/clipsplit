# ClipSplit

Turn one long video into short, vertical, ready-to-post clips for TikTok, Reels and Shorts.

Live site: https://unanswered0001-cmyk.github.io/clipsplit/

- Drop in a long video. ClipSplit scores every moment by sound (energy, reactions, pauses, dead air), picture (scene changes, motion) and, optionally, words (strong opening lines), then cuts the best clips at sentence breaks.
- Captions come from a small speech-to-text model (Whisper tiny, via transformers.js) that runs on the visitor's device.
- Smart crop follows the action; or keep the whole picture over a blurred background.
- Everything runs in the browser. Videos are never uploaded.

Plans: Creator $8/month (7-day trial, 20 long videos a month) and Studio $25/month (unlimited, branding, extra caption styles, save all). Payments go through the `clipsplit-api` Cloudflare worker in `worker/` and the AIIV Stripe account. See SETUP.md.

A business of AIIV.
