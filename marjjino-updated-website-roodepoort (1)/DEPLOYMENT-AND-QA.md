# Marjjino Transport Services — deployment and QA handoff

## Project status and scope

The supplied project folder contained only `MARJJINO-TLJ-CODING-AGENT-HANDOFF.md`; the referenced previous HTML deliverable and original artwork were not present. The current website is therefore a self-contained static implementation based on that handoff, not an edit to the missing source. It uses no build step, external packages, remote fonts, image requests, form backend, or analytics.

## Included files

- `index.html` — responsive single-page website, accessible navigation, quote form, metadata and LocalBusiness JSON-LD.
- `assets/marjjino-main-banner.webp` — optimized version of the client-supplied main promotional artwork.
- `assets/tipper-rubble-removal.webp` — generated illustrative supporting image; not a photograph of Marjjino’s actual fleet.
- `privacy.html` — POPIA-conscious draft privacy notice reflecting the WhatsApp-only flow; client review is required.
- `robots.txt` — crawl rules; check and serve from the final domain.
- `sitemap.xml` — valid XML using the reserved `.example` host as a placeholder. Replace before launch.
- `MARJJINO-TLJ-CODING-AGENT-HANDOFF.md` — original project handoff.

The hero now uses the client-supplied Marjjino promotional artwork. One supporting tipper/rubble image is AI-generated and clearly labelled as illustrative, not a photograph of Marjjino’s actual fleet or a completed client job. Other service gallery visuals remain original vector illustrations. No verified testimonials have been fabricated or published.

## Local preview

Open `index.html` directly in a modern browser. No installation or build is needed. The quote form navigates to a WhatsApp draft at the supplied number. A customer must review and send the draft; this website does not store or submit enquiries to Marjjino.

## Before deployment

1. Confirm the recipient phone/WhatsApp number (`+27 63 555 2284`), its owner, and that the WhatsApp account accepts quote enquiries.
2. Confirm the production domain and hosting, then replace the reserved `.example` sitemap URLs. Add the sitemap directive to `robots.txt`.
3. Add a canonical URL, `og:url`, and a client-approved 1200×630 social image after the domain and image are confirmed.
4. Confirm service areas, operating hours, service terms, vehicle/driver details, load restrictions, prices, booking/payment/cancellation terms and any claims before publishing them. Current copy deliberately avoids making these claims.
5. Supply approved logo, real vehicle/project photographs and image-use permissions. Optimize photos to modern formats with appropriately sized fallbacks and descriptive alt text.
6. Confirm the responsible legal entity and privacy contact, lawful basis, retention/deletion policy, security practices, any processors, and final POPIA wording. If analytics or other tracking is requested, get client approval and implement the required privacy/consent approach before adding it. GA4 is not installed.
7. Test on current iOS Safari, Android Chrome and desktop browsers; confirm keyboard navigation, actual WhatsApp recipient/message, telephone dialing and all service details.
8. Upload only this project’s approved static files to the client-authorized hosting target. Do not publish, connect a domain, change DNS or submit to Google without explicit authorization.

## QA report

### Verified in the available environment

- Responsive CSS breakpoints cover mobile, tablet and desktop layouts; the layout uses no remote assets.
- Navigation uses semantic links and a mobile button with expanded state, link-close behavior and Escape handling.
- Quote fields have labels, required validation, bounded lengths, native validity reporting, phone-character validation and a preferred-date minimum.
- The form includes name, phone, service, collection, destination, optional date and optional job details in the encoded WhatsApp draft. It does not claim that a request was stored or booked.
- Telephone and WhatsApp links use the handoff's supplied number.
- Semantic landmarks, skip links, visible focus, live form status, descriptive illustration alternatives and reduced-motion handling are included.
- SEO title/description, Open Graph title/description/type and conservative LocalBusiness structured data are included. No unsupported address, area, URL, rating or business hours are asserted.
- Privacy, sitemap and robots configuration files are present. Sitemap domain and privacy notice remain explicitly marked for confirmation.
- Inline JavaScript parses, embedded JSON-LD parses as JSON, sitemap parses as XML, and all same-page fragments and local file links resolve.
- In the integrated browser at 1440px, 768px, 390px and 320px viewport widths, document width did not exceed the viewport width.
- Mobile navigation opened and closed with Escape while restoring its collapsed state.
- Empty required fields blocked submission; malformed phone text was rejected; valid details passed and produced an intercepted WhatsApp URL addressed to `27635552284` with the service, contact, route, optional date and job notes in the encoded draft. The message was not sent.
- Homepage and privacy page rendered without browser JavaScript/console errors in the available browser.
- Editor diagnostics reported no issues in `index.html` or `privacy.html`.

### Not yet verified in a real browser/device

- Cross-browser visual rendering and browser-console checks on current iOS Safari, Android Chrome and independent desktop browsers.
- WhatsApp launch with the client's actual receiving account and telephone dialing on a phone. Automated QA intercepted the WhatsApp request and did not send a message.
- Full screen-reader and keyboard-only testing, automated accessibility/performance audits, and external structured-data validation.
- Cross-browser image checks. The site now uses two optimized local WebP images plus inline vector graphics. Confirm their rendering on current iOS Safari, Android Chrome and desktop browsers.
- Production internal-link checks and Google Search Console verification; there is no confirmed production domain.

The items above require real browser/device or deployment access and client details. Do not represent them as passed based on the source or the limited local checks alone.

## Client information checklist

- Confirmed phone and WhatsApp recipient.
- Production domain, authorized hosting target and deployment approval.
- Service coverage, towns/suburbs and long-distance availability.
- Operating hours and holiday hours.
- Fleet/vehicle specifications and approved real photos.
- Whether hire includes an operator/driver, booking lead times and load/material restrictions.
- Pricing permission, quote validity, payment/deposit, cancellation and booking terms.
- Approved logo, testimonials and permission to publish any customer names, images or review text.
- Public business address and registration details only if verified and intended for publication.
- Privacy responsible-party identity, contact, lawful basis, retention/deletion and security practices.
- Approval for analytics or other trackers, and relevant account IDs/consent requirements, if wanted.

## Production-readiness assessment

**Status: Not ready to publish yet.** The static website and draft configuration are prepared for client review. Launch is blocked on the confirmed domain, client verification of business/contact/privacy information, approved brand and project assets, and the outstanding browser/device and accessibility/performance QA above. No deployment, DNS change or Google submission has been performed.


## Update applied — 7 December 2026
- Confirmed phone/WhatsApp contact is **063 555 2284** (`+27 63 555 2284`).
- Confirmed service area wording: **Roodepoort and surrounding areas**. This is shown in the homepage copy, service-area references, metadata and LocalBusiness `areaServed`.
- Added illustrative images for Moving & Removals and Goods Transport to the Services Gallery.
- Kept the supplied Marjjino main banner and existing tipper/rubble-removal image.
- Supporting gallery images are illustrative, not photographs of Marjjino's own fleet or completed jobs. Replace them with client-approved photographs when available.
- Rechecked local asset references and WhatsApp links in the updated package.

## Still required before production
- Replace `marjjino.example` in `sitemap.xml` with the actual client-owned domain and update the sitemap URL in `robots.txt`.
- Confirm domain registrar/DNS access and written client approval before connecting the domain.
- Test WhatsApp on a real phone and confirm the correct Marjjino account receives enquiries.
- Confirm the client-approved privacy notice and business details before treating the privacy page as final.
