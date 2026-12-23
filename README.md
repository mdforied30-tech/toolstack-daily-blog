# ToolStack Daily — Cloudflare Pages test blog

Static HTML/CSS site. No build step, no external fonts or scripts.
Placeholder domain used in canonical/OG/sitemap: `https://toolstack-daily-5xw.pages.dev/`
(update these if the final Pages project name differs).

## Deploy on Cloudflare Pages
Option A (Git): push this folder to a GitHub repo, then in Cloudflare dashboard
Workers & Pages → Create → Pages → Connect to Git → select repo.
- Build command: (leave empty / none)
- Build output directory: `/` (root of this folder)
Option B (direct upload): Workers & Pages → Create → Pages → Upload assets,
drag this folder's contents in. No build command needed.

After deploy:
1. Confirm the real `*.pages.dev` URL; if it is not `toolstack-daily-5xw.pages.dev`,
   find-replace that domain in all `.html`, `robots.txt` and `sitemap.xml`.
2. Add the site to Google Search Console and submit `sitemap.xml`.
3. Only add Adsterra/AdSense code after that domain is approved by the network.

## Add an article
1. Copy an existing article `.html` file to a new slug, e.g. `canva-free-limits.html`.
2. Update title, meta description, canonical/OG URLs, JSON-LD headline,
   cover gradient/tag, body, FAQ and the two related links.
3. Add a card for it in `index.html` and a `<url>` entry in `sitemap.xml`.
4. Articles must be original/rewritten — never copy the Blogger version
   (duplicate-content risk). Verify free limits on the official pricing page
   and note the check date in the article.

## Ad slots (placeholders only — no real ad code yet)
Marked with `<div class="ad-slot">Advertisement</div>`:
- Homepage: one slot above the article grid.
- Each article: one slot below the intro, one at the article end (after FAQ).
Replace the placeholder div with the network's ad code only after approval.
Keep formats clean (banner/native). No popunder/social bar if AdSense runs
on the same site.

## Files
- `index.html` homepage card grid · `about.html` · `contact.html` (X only)
- `privacy.html` · `404.html` · `robots.txt` · `sitemap.xml` · `style.css`
- 5 articles: Notion, iLovePDF, Photopea, Calendly, HubSpot free-plan limits
