# psybersoft-site

The static site for [psybersoft.com](https://psybersoft.com) — PsyberSoft LLC's one-page company site.

## Layout

| Path | What it is |
|---|---|
| `public/index.html` | The whole site: one self-contained file with inline styles |
| `public/_headers` | Security headers Cloudflare applies to every response |
| `wrangler.jsonc` | Tells Cloudflare to serve `./public` as static assets (Worker name `psybersoft-site`) |

## Deploying

Cloudflare is connected to this repo (Workers Builds). A push or merge to `main` runs `npx wrangler deploy` and goes live on psybersoft.com. There is no build step and nothing to upload by hand. Change files under `public/` through a pull request.

To look at it locally, serve the folder with any static file server, for example `python3 -m http.server --directory public 8080`.

## Rules for this site

- **No script, form, cookie, analytics, web font or any other third-party request.** The contact link is a `mailto:`.
- **The Content-Security-Policy lives in two places**: the `<meta>` tag in each page and `public/_headers`. Change both together.
- Do not claim that PsyberSoft develops or owns any artist's work, and do not use a platform product name. The wording is deliberate; ask before changing it.
- Keep the existing look: paper and ink, serif headings, mono labels, light and dark.

## Related

- The contact address `contact@psybersoft.com` is a Proton Mail address. Its MX, SPF, DKIM and DMARC records sit in the Cloudflare zone for `psybersoft.com` and must stay **DNS only** (grey cloud), never proxied.
- `www.psybersoft.com` redirects to the bare domain (a Cloudflare redirect rule), and plain HTTP redirects to HTTPS.
- The platform this site describes is built in a separate, private repository.
