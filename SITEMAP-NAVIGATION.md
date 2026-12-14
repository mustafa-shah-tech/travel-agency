# Sitemap and navigation — Task 06
Date: 2026-12-14 | Proposed documentation baseline; client approval pending.
Sources: PRD.md (P01–P09), DESIGN-SPECIFICATION.md, TECH-STACK.md.

## Canonical public routes
| ID | Label | Route | Primary action |
|---|---|---|---|
| P01 | Home | / | Request a flight quote |
| P02 | About Us | /about | Contact agency |
| P03 | Flight Tickets | /flights | Start shared inquiry |
| P04 | Domestic Flights | /flights/domestic | Prefill domestic route |
| P05 | International Flights | /flights/international | Prefill international route |
| P06 | Special Offers | /offers | Request private quote |
| P07 | Group Bookings | /group-bookings | Request group quote |
| P08 | Contact Us | /contact | Contact via approved channels |
| P09 | FAQs | /faq | Find answers / contact |
All nine core pages preserved. Shared inquiry at /flights#inquiry; homepage inline form uses #inquiry locally. Proposed privacy notice /privacy subject to approval, not a tenth marketing page. Custom 404 returns HTTP 404 and links home/flights/contact. No public fare, checkout, account or live booking pages.

## Desktop
Logo links home; Home, Flights disclosure (Flight Tickets, Domestic Flights, International Flights), Offers, Group Bookings, About, FAQs, Contact. Primary CTA Request a Quote. On narrower desktop collapse into accessible drawer rather than crowd header. Floating selective glass with contrast-safe opaque fallback. Disclosure button separate from destination link, aria-expanded, Escape dismissal, keyboard focus visible. Active page aria-current=page, parent category styled without mislabeling active page.

## Mobile
Logo, menu button, accessible drawer containing all core links and expandable Flights category; 44px touch target design goal. Modal drawer traps focus, Escape closes, returns focus, prevents background scroll; no hover dependence. Native scrolling and reduced-motion fallback. Quote shortcut and WhatsApp floating action must not overlap each other, form, safe areas or keyboard; hide/reposition when necessary. Footer repeats all core routes, approved phone/email/WhatsApp/social links and privacy notice. No fabricated agency details.

## Navigation and conversion flows
Home → shared inquiry (trip details → contact/review → submit → persisted reference).
Domestic/International → destination/route card → /flights#inquiry with validated non-personal route prefill; offers follow same pattern. Prefer local state or allowlisted airport identifiers in query parameters; never put names, email, phone, travel dates, secrets or inquiry references in URLs. Group Bookings → group inquiry variant (group size, route, dates, contact); same secure submission pipeline. Contact → website inquiry or approved external WhatsApp/phone/email; WhatsApp click is not an inquiry record. FAQs → relevant flight or contact page. Submission success stays in form state, explicitly not a confirmed booking; no public record lookup. Back navigation and validation errors preserve appropriate in-memory form values; no persistent PII in browser storage. No mandatory customer login.

## Protected admin route proposal
/admin/login (unauthenticated entry); /admin (overview); /admin/inquiries and /admin/inquiries/:id; /admin/customers and /admin/customers/:id; /admin/bookings and /admin/bookings/:id; /admin/destinations; /admin/offers; /admin/testimonials; /admin/content; /admin/settings (only approved settings); optional staff/audit screens subject to role scope. Server validates session and permission for every private API request; URL knowledge is never authorization. Logout clears session. Unauthorized users receive safe login/403 handling; validate return paths to avoid open redirects. No sensitive data in URL parameters or logs. Admin excluded from public navigation and XML sitemap; noindex is not security. API reserved /api, never caught by public or admin fallback routing. Detailed admin wireframes in Task 08 and API contracts in Task 10.

## SEO and routing rules
Lowercase hyphenated canonical URLs, no trailing slash except root as proposed convention; redirect alternate forms consistently, preserve safe query parameters only. Sitemap.xml lists canonical published indexable public pages, not hash anchors, draft content, private records, admin/API or form success states. Canonical metadata ignores prefill query values. Breadcrumbs on nested flight pages with correct links; HTML navigation works without animation. Public links use meaningful labels and crawlable anchors. Dynamic route/offer detail pages not baseline; add only after explicit scope decision. Genuine 404 for unknown routes; no SPA catch-all hiding public errors. Task 13 elaborates SEO.

## Verification plan
Documentation review: each PRD page has exactly one canonical route and navigation entry; shared inquiry and all four contact channels reachable; admin isolated; no public prices. After approval test all routes at mobile/tablet/desktop, keyboard and screen reader navigation, dropdown/drawer focus, reduced motion, no-JS links, active state, browser back/forward, prefill validation, success/error handling, direct deep links, 404 status, canonical redirects and sitemap exclusions. No runtime tests performed now.
Next: Task 07 public page wireframes. No implementation, dependencies, purchases or deployment authorized.
