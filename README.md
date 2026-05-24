# Print and Co 3D — Holding Page

Temporary holding page served at `printco3d.com` while the real storefront is rebuilt.

## What it is
- Single static `index.html`
- Brand colors (cream/navy), logo, contact email, Instagram link
- Mobile responsive
- ~3KB total + 105KB logo

## Deploy
Cloudflare Pages, connected to this repo. Auto-deploys on push to `main`.
Custom domain: `printco3d.com` (root) and `www.printco3d.com`.

## Replace
Once the real storefront is back, remove the Pages deployment from the printco3d.com domain in Cloudflare (Pages project settings → Custom domains → remove printco3d.com), then point DNS back at the storefront origin.
