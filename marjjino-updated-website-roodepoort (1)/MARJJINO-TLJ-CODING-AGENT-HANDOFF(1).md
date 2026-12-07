# Marjjino Transport Services — TLJ Digital Solutions handoff

## Project status
A polished, responsive, single-page website has been prepared as a standalone HTML deliverable. It preserves the original Marjjino promotional truck artwork and the supplied contact number, and credits TLJ Digital Solutions as the website designer/developer.

## Main deliverable
- `marjjino-transport-website-tlj-upgraded.html`
- No build step or package installation is required for the current standalone version. Open it in a browser to preview.

## Implemented
- Responsive layout for desktop, tablet and mobile.
- Sticky navigation and accessible mobile navigation toggle.
- Updated visual identity, typography, spacing, service cards and calls to action.
- Existing promotional artwork retained as an embedded image.
- Service descriptions for truck/tipper hire, rubble removal, garden refuse removal, property moving, goods transport, and long-/short-distance transport.
- Quote enquiry form that validates required fields and prepares a WhatsApp message to `+27 63 555 2284`.
- Click-to-call and WhatsApp links.
- How-it-works section, FAQs, contact prompts and footer.
- Basic SEO title/description, Open Graph metadata and LocalBusiness structured data.
- Accessibility basics: semantic landmarks, skip link, labels, focus styles, live form status, reduced-motion support.
- Footer attribution: TLJ Digital Solutions (`https://tljdigital.co.za`).

## Important: verify before going live
The original demo only supplied the business name, service list and phone/WhatsApp number. Do not invent or publish unverified business claims. Confirm these items with the client:

1. Correct WhatsApp/phone number and who receives enquiries.
2. Actual service area(s), towns/suburbs and whether long-distance work is nationwide.
3. Business address (only if it should be public), operating hours and holiday hours.
4. Vehicle types, load capacities, fleet photos and any restrictions on loads/materials.
5. Whether truck/tipper hire includes an operator/driver, and any minimum hire periods.
6. Booking lead times, payment terms, deposits, cancellation terms and quote validity.
7. Whether prices or starting prices may be published.
8. Approved logo/brand assets and real project/vehicle photographs.
9. Business registration details and any applicable insurance, permits or credentials before making claims about them.
10. Privacy policy and consent wording if customer details will be stored or processed beyond the user's WhatsApp app.

## Technical handoff / production tasks
- Confirm the final domain and hosting target; then add the correct canonical URL and final Open Graph URL/image.
- Add a favicon and social-sharing image (prefer a dedicated compressed 1200×630 image rather than the embedded poster artwork).
- Create `robots.txt` and `sitemap.xml` after the production domain is known.
- Compress and serve the hero artwork as WebP/AVIF with a fallback; it is currently embedded as a large data URI, so extracting and optimizing it will reduce HTML transfer size.
- Test on current iOS Safari, Android Chrome and desktop browsers, including keyboard-only navigation.
- Test WhatsApp links on an actual phone and verify the correct business account receives the message.
- If a real online form/CRM is required, replace the WhatsApp-only submit flow with a secure server/API endpoint, spam protection, validation and a privacy notice. The current form does not store or email submissions and does not confirm bookings.
- Add analytics and conversion tracking only after the client approves the privacy/cookie approach and the relevant account IDs are supplied.
- Confirm LocalBusiness schema fields against verified business details; update `areaServed` if necessary and add address/hours only when confirmed.
- Run Lighthouse / accessibility checks and fix any issues found after deployment.

## Notes for the coding agent
Keep Marjjino as the customer-facing brand. TLJ Digital Solutions is the design/development credit, not the transport service provider. Preserve the client's contact details unless explicitly updated. Avoid fabricated testimonials, ratings, years in business, fleet size, guarantees, service-area claims or certifications. The quote form currently opens WhatsApp with a prefilled message; it is not a backend booking system.
