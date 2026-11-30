# Glazed Pottery Shop social sharing launch — 2026-11-30

- Approved card: `public/assets/glazed-social-card-v1.jpg`, 1200 × 630, 61,410 bytes, progressive JPEG. Editable source: `design/glazed-social-card-v1.svg`.
- Imagery: existing Glazed logo and `public/assets/chip-dip-white.jpeg`. The card was inspected at full size and at a 300 px wide thumbnail; branding and essential text remain legible, with no essential content near the image edges.
- Production page: `https://glazedpotteryshop.com/`. Production image: `https://glazedpotteryshop.com/assets/glazed-social-card-v1.jpg`.
- Deployed through `Jessie2e/glazed-pottery-shop` on `main` at commit `5d7a879`; the existing Cloudflare Pages deployment serves the site.
- Verified on the final domain: initial HTML returned HTTP 200 with all 16 Open Graph and Twitter/X tags; image returned HTTP 200, `image/jpeg`, 1200 × 630, and matched the local SHA-256 hash. The same results were obtained with normal, `facebookexternalhit`, `Twitterbot`, and `LinkedInBot` user agents. `www` redirects to the root domain.
- Existing SEO description and website layout were unchanged. Phone (390 px), tablet (768 px), and desktop (1280 px) had no horizontal document overflow; shop navigation and cart open/close worked. The exact footer credit remains present.
- Platform debugger limit: Meta Sharing Debugger requires Facebook login; LinkedIn Post Inspector redirected to login. Their cached previews could not be inspected or refreshed here. A signed-in user can rescrape `https://glazedpotteryshop.com/` in those tools if an old preview remains.
- Pre-existing SEO observation, outside this social-card change: `/robots.txt` and `/sitemap.xml` currently return the SPA HTML fallback, and no canonical link tag is present. No SEO settings were changed as part of this launch.
