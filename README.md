# chimenticonsulting.com

One-page site for Chimenti Consulting, LLC. Plain HTML/CSS, no build step.

- `site/index.html` is the page. Everything in `site/` is published by `.github/workflows/publish.yaml` on every push to `main`.
- **Booking link:** edit the one `window.BOOKING_URL = ...` line near the top of `site/index.html`.
- `site/larmor500/` is the NMR simulator, still served at `/larmor500/`.

## Custom domain

Because the site deploys through GitHub Actions, no `CNAME` file is needed. Set the domain in
**Settings → Pages → Custom domain** (`chimenticonsulting.com`), then tick **Enforce HTTPS** once the certificate is issued.
Visitors to `mchimenti.github.io` are then redirected automatically.
