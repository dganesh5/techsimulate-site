# techsimulate.live

Personal site: writing, demos, and small products. Astro static site on GitHub Pages.

## Run locally

```bash
npm install
npm run dev
```

## Add a post

Add `src/content/blog/<slug>.md` with frontmatter `title`, `description`, `date` (and optional `draft: true`), then push to `main`. GitHub Actions builds and deploys.

## Hosting and DNS (decisions)

- Host: GitHub Pages (free, HTTPS via Let's Encrypt). `public/CNAME` holds the custom domain.
- DNS: stays at Namecheap (BasicDNS).
  - `@` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  - `www` CNAME: `dganesh5.github.io.`
  - Namecheap parking and URL redirect records removed.
- Future apps go on subdomains (e.g. `evals.techsimulate.live`, `demos.techsimulate.live`) as CNAMEs to Railway services.
- Astro pinned to v5 because v7 needs Node >= 22.23 and this Mac has 22.13.

## Why the site loaded only sometimes (before)

Namecheap's default apex record pointed at its URL redirect server, which answers HTTP but not HTTPS. Browsers try HTTPS first, so `https://techsimulate.live` hung. `www` worked because it pointed at the parking page, which has HTTPS.
