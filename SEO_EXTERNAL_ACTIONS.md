# Remaining external / owner actions

These are not included in the subset package because they require account access, legal/privacy decisions or asset replacement approval.

1. **Google Search Console / indexing**
   - Verify the domain property.
   - Submit `sitemap.xml`.
   - Inspect the homepage, product page and five new landing pages.
   - Confirm indexing and fix any crawl errors.

2. **GA4 / privacy**
   - GA4 currently exists only on `/` and `/extract-exp-realty-data/`.
   - Privacy policy says analytics should be updated before deploying more services.
   - Decide consent/tracking approach, update policy, then add tracking sitewide if approved.

3. **Visible PII asset replacement**
   - `image-sitemap.xml` is cleaned, but `extension-preview-1.png` and `extension-preview-3.png` are still referenced visibly on about, contact, FAQ, features and other pages.
   - Replace or remove those assets on all affected pages; do not re-upload them.
   - The image files themselves should be removed from production after replacement.

4. **Mobile navigation**
   - The primary text nav is hidden below 600px; the header CTA remains visible.
   - A mobile menu/navigation pattern needs design approval.

5. **Other thin pages**
   - `/realtor-data-extractor/`
   - `/website-data-extractor/`
   - `/structured-data-extractor/`
   - Consider consolidating or expanding them.

6. **Old mockup assets**
   - The eXp case-study page still uses older illustration/mockup images.
   - Replace with verified assets or remove.

7. **Backlinks / listings**
   - No submissions were made.
   - Prepare/update: Chrome Web Store listing, Product Hunt, AlternativeTo, SaaSHub, Peerlist, Forg, relevant real-estate/SaaS directories.
   - No paid link packages, fake reviews or PBNs.

8. **Index/traffic expectations**
   - Organic traffic is not guaranteed in one week.
   - After GSC submission and indexing, expect initial impressions in days-weeks and meaningful long-tail clicks over 4-8 weeks.
