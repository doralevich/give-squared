# Give Squared — givesquared.org

One-page static website for Give Squared, a 501(c)(3) non-profit
organization. No build step — `index.html` + `logo.png` at the repo root,
deployable as-is on Vercel (or any static host).

- The "Contact Us Today" buttons open `mailto:info@givesquared.org` in a
  new window (3 buttons + footer link — search/replace if the address
  changes).
- `logo.png` is the client-supplied mark (264×120).
- Footer includes the required "501(c)(3) Non-Profit Organization" line.

## Deploy

Vercel → Add New → Project → Import this repo (static, no configuration),
then add `givesquared.org` + `www.givesquared.org` under Settings → Domains
and update DNS as prompted.
