# AI Family Maker — website

Static website for the AI Family Maker Android app on Google Play. Plain HTML + CSS, no build step.

| File | Purpose |
|---|---|
| `index.html` | App introduction (landing page) |
| `policies.html` | Privacy Policy |
| `terms.html` | Terms of Use |
| `app-ads.txt` | Authorized ad sellers |
| `404.html` | Not-found page |
| `assets/` | `style.css`, `icon.svg`, screenshots in `img/` |
| `site.json` | Site metadata (source for future updates) |

## Deploy

**Vercel:** Add New → Project → import this repo. Framework preset **Other**, no build command, output directory `.`. Add your domain in Settings → Domains.

**Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → choose this repo. Framework preset **None**, build command empty, output directory `/`. Add your domain in Custom domains.

## Store settings

- **app-ads.txt** must be reachable at `https://<your-domain>/app-ads.txt`, and that domain must match the developer website declared on Google Play.
- **Privacy Policy URL:** `https://<your-domain>/policies.html`
- **Data deletion URL** (Google Play › Data safety): `https://<your-domain>/policies.html#delete-data`
