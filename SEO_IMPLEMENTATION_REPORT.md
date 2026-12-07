# SEO landing pages and in-file fixes

**Date:** 7 December 2026
**Scope:** Subset update only. No full-site ZIP.

## New pages

- `/zillow-scraper/`
- `/realtor-com-scraper/`
- `/all-in-one-real-estate-scraper/`
- `/real-estate-data-extraction/`
- `/onereal-data-extractor/` — includes current-support caveat

## Upgraded pages

- `/extract-exp-realty-data/` — commercial landing content, no old fake-image references
- `/business-data-extractor/` — substantive business-directory landing
- `/website-to-csv/` — substantive CSV workflow landing, illustrative table labeled

All pages include unique titles, descriptions, canonicals, Article/FAQ/BreadcrumbList JSON-LD, breadcrumbs, internal links and the current site shell.

The new/upgraded pages use the site light palette: white surfaces, dark ink, soft grey body text and purple accents. Each was expanded with additional platform-specific workflow, field, data-quality, pagination and CSV sections; current word counts are approximately 611–779 words.

## In-file technical fixes

- Homepage FAQ Q5 schema now exactly matches visible Q5
- `/pricing/` title, description, visible Pro Monthly price, CTA and Product schema now use $29
- `/llms.txt` now uses $29 and lists the new platform guides
- `/sitemap.xml` includes the five new pages and `/pricing/`
- `/image-sitemap.xml` no longer lists the PII `extension-preview-1.png` or `extension-preview-3.png`
- Product page adds `og:image:alt`
- Homepage trust cards link to the new platform pages
- Product platform H3s link to the new platform pages
- New/upgraded pages cross-link to the hub, product and CSV pages

## Package contents

Only changed/new website files are included; no full site ZIP. See `SEO_CHANGED_FILES.txt`.

## Verification

- 8 landing pages have H1, title, description, canonical, FAQ content and holiday bar
- FAQ schema/visible parity on homepage
- Sitemap and image sitemap parse as valid XML
- Broken internal links: 0 across the overlaid verification site
- `llms.txt` contains no $49 Pro Monthly
- Image sitemap contains no PII preview filenames
- Pricing CTA no longer says $49/Month

## External / remaining work

See `SEO_EXTERNAL_ACTIONS.md`. Search Console, GA4/privacy, mobile navigation and backlink submissions require account or owner decisions.
