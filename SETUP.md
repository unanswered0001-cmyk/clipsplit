# ClipSplit setup

## Website
GitHub Pages serves `index.html`, `terms.html` and `privacy.html` from the `main` branch (Settings → Pages → Deploy from a branch → main → / (root)).
The repository must be public for free GitHub Pages.

## Payments
1. In Stripe (account AIIV), create the products "ClipSplit Creator" ($8/month) and "ClipSplit Studio" ($25/month), and a customer portal configuration that allows switching between them.
2. Put the price IDs and portal configuration ID in `worker/wrangler.toml`.
3. Create the Cloudflare worker `clipsplit-api` from `worker/index.js` with those variables, plus secrets `STRIPE_SECRET_KEY` (same live key as RankCut), `CODE_SECRET` (new random value, never change it) and optionally `ADMIN_KEY`.
4. Put the worker address in `index.html`: `<meta name="clipsplit-api" content="https://clipsplit-api.unanswered0001.workers.dev">`.

Creator usage is stored on each Stripe subscription as metadata `cs_used` / `cs_period`.
Access codes look like `CS-xxxx-xxxx` and only work on ClipSplit.

## Speech model
Captions load `@huggingface/transformers@3.8.1` from cdn.jsdelivr.net and the `Xenova/whisper-tiny` model from huggingface.co in the visitor's browser, the first time they turn on "Read the words".
