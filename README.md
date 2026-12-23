# clovesoft.com

Static site for Clovesoft: home page, privacy policy (`/privacy/`) and a 404 page. No build step, no cookies, no
analytics, no third-party requests.

- Preview locally: `python3 -m http.server 8765` in this folder, then open http://127.0.0.1:8765
- Deploy: Cloudflare (Workers & Pages) → upload this folder, custom domain `clovesoft.com`.
- New app: add a card to `index.html` and a section to `privacy/index.html` (data it reads, providers, retention), and
  update the effective date at the top of the policy.
- Keep the policy true: if an app starts reading new data or using a new provider, update it before release.
