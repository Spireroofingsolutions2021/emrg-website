# EMRG website — working rules

- Static site, no build step. Netlify deploys `main` automatically (publish dir = repo root).
- After every push, update `version.txt` to the new commit's subject + date, push, then confirm the change is live by fetching
  https://www.emrgrestoration.com/version.txt?v=<anything-unique>. If it still shows the old value after ~2 minutes, the Netlify deploy failed: tell Shan, don't claim it's live.
- Keep each page's preview artifact in sync when one exists.
- Design rules: EMRG palette only (no black), light backgrounds, Saira (display) + Barlow (body), angular shapes, no copyrighted photos, no unverified claims.
- This repository may be public. Never commit secrets: no passwords, API keys, tokens, webhook URLs (Zapier/AccuLynx), or customer data. Keep any such values in Netlify environment settings instead.
