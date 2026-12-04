# Holiday 2026 campaign — delivery notes

**Prepared:** 4 December 2026
**Pricing verified:** 4 December 2026
**Scope:** Website only. The Chrome extension and `/pricing/` were not touched.

---

## 1. Files to upload

These are the only deployable files. Paths are relative to the website repository root.

| Repo path | Status | What changed |
|---|---|---|
| `/holiday-2026.css` | **New** | Shared, scoped holiday styles: lavender, midnight violet, champagne gold. No existing selectors are overridden. |
| `/index.html` | **Modified** | Added stylesheet link, slim holiday banner above the header, a holiday promotional section before the pricing block, and the Pro Monthly card updated from $49 to $49 crossed out / $29. JSON-LD now carries the confirmed $29 holiday offer. |
| `/chrome-extension/index.html` | **Modified** | Added stylesheet link, a matching midnight-violet holiday band above the pricing cards, the same Pro Monthly price treatment, and confirmed holiday metadata. JSON-LD now carries the confirmed $29 holiday offer. |

Everything under `previews/` is for visual review only. **Do not upload the previews.**

`/pricing/` was not copied, edited, or replaced.

---

## 2. Confirmed pricing

Whop checkout was confirmed by the site owner on 4 December 2026. The same checkout page offers both billing options:

- **Pro Monthly:** $29/month, regularly $49/month.
- **Pro Annual:** $190/year.
- The free plan still grants the first **100 records**.
- Both billing options are selectable on the same Whop product page.

The visible campaign matches this pricing. On both pages, **$49 appears only as the crossed-out regular-price reference**, never as the current checkout price. There is no countdown, deadline, or scarcity language.

All CTAs use the existing confirmed Whop URL: `https://whop.com/b2bprospects-6e99/b2bprospects-pro/`.

---

## 3. SEO metadata and structured data

The product page metadata now represents the confirmed offer:

- **Title / OG title / Twitter title:** `Chrome Extension Plans & Holiday Offer | B2BProspects`
- **Meta description / OG description / Twitter description:** `Chrome extension: first 100 records free. Holiday offer: Pro Monthly $29/month (regularly $49). Pro Annual $190/year. Extract supported directory data to CSV.`

The homepage metadata does not contradict the offer; it makes no price claim and continues to describe the first 100 records as free.

Both pages carry valid JSON-LD with three offers:

| Offer | Price | Note |
|---|---|---|
| Free plan (first 100 records) | `0` USD | Unchanged |
| Pro Monthly (Holiday offer) | `29` USD | Description records the $49 regular price |
| Pro Annual | `190` USD | Unchanged |

The Pro Monthly offer reads: `"name":"Pro Monthly (Holiday offer)","price":"29","priceCurrency":"USD","description":"Holiday offer; regular price $49/month."`

Visible pricing, metadata and JSON-LD now agree. No pre-verification wording remains in either file.

---

## 4. Deployment steps

1. Commit on a separate branch; do not overwrite the live branch directly.
2. Add `holiday-2026.css` at the repository root.
3. Replace `index.html` and `chrome-extension/index.html` with the delivered files.
4. Leave `pricing/index.html` exactly as it is.
5. Preview the Pages build at mobile and desktop widths.
6. Click every "Get Pro" / "Get Started" button and confirm the checkout opens with both monthly and annual options at the confirmed prices.
7. Run both pages through Google's Rich Results Test to confirm the `SoftwareApplication` offers are valid.
8. Merge and hard-refresh only after owner approval.

Do not deploy without approval.

## 5. Rollback

Restore the two original HTML files from the source ZIP and either delete `holiday-2026.css` or leave it unused. No other file depends on it.

---

## 6. Testing performed

- **JSON-LD:** both pages parse as valid JSON. Offers read Free $0, Pro Monthly (Holiday offer) $29, Pro Annual $190. The Pro Monthly description records the $49 regular price.
- **Metadata:** the product page title, description, Open Graph and Twitter tags consistently describe the confirmed $29 holiday offer and $190 annual plan. Description length is within normal search-result limits.
- **Visible pricing:** both pages show the Pro Monthly card at ~~$49~~ $29/month, the holiday bands at $29/month, and Pro Annual at $190/year.
- **Structure:** parsed with `lxml`; the banner is a direct child of `<body>` before the header, the promo section sits before the pricing section, and the product band sits inside the pricing container immediately before the cards.
- **Duplicate IDs:** none introduced on either page.
- **CSS:** braces balanced; every rule is scoped to a `holiday-*` class; no existing selector is redefined. The stylesheet is unchanged from the reviewed version.
- **Content preservation:** apart from the holiday additions, the corrected metadata and the JSON-LD pricing, existing page text is unchanged.
- **Visual review:** banner, promo card, pricing cards, and product band rendered at 490 px (mobile) and 960 px (desktop component width). The banner stays on one line; the promo card and product band switch correctly between stacked and multi-column layouts.
- **Not tested here:** full-page rendering in a real desktop browser, an end-to-end purchase, live Google indexing, and Lighthouse/Core Web Vitals. The live site could not be fetched from this environment.
- **Not deployed.** No file was published.

---

## 7. Remaining manual checks before launch

1. Review both full pages in a real browser at desktop and mobile widths.
2. Complete one end-to-end buyer-path check at $29/month and confirm the annual option shows $190/year. The owner has already confirmed both options; this is the final pre-launch repetition.
3. Confirm $49 remains the genuine regular price so the crossed-out reference stays honest.
4. Run both pages through Google's Rich Results Test.
5. Obtain owner approval, then deploy.

---

## 8. Change log

1. **Initial holiday build (4 December 2026):** banner, homepage promo section, product band, pricing-card treatment, shared stylesheet.
2. **Accuracy correction (4 December 2026):** product-page metadata no longer presented $49 as the current price; JSON-LD temporarily returned to the regular $49 while checkout verification was outstanding.
3. **Final pricing verification (4 December 2026):** Whop checkout confirmed at $29/month with the $190/year annual option. Pro Monthly JSON-LD updated from $49 to $29 on both pages, with the $49 regular price recorded in the offer description. Pre-verification wording removed from metadata and source comments. README updated to record the confirmation.
