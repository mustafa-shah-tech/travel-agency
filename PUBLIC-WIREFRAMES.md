# Public page wireframes — Task 07
Date: 2026-12-14 | Low-fidelity documentation only | Client approval pending.
Sources: PRD.md, DESIGN-SPECIFICATION.md, SITEMAP-NAVIGATION.md, TECH-STACK.md.
These text wireframes specify order and interaction, not rendered screens or production code. All imagery, branding, routes and business claims are placeholders pending approval.

## Shared layout
Desktop: 12-column grid, maximum content width 1280px; tablet 8 columns, mobile 4 columns. Header: logo, navigation, quote CTA; mobile accessible drawer. Footer: nine links, approved contact/social channels, proposed privacy notice. Floating WhatsApp and quote shortcut must not cover inputs, keyboard or each other. Semantic headings and source order follow mobile reading order; keyboard navigation and reduced-motion fallback. Light-first surfaces, midnight cinematic sections, ocean CTA, gold decoration. No glass on inputs; selective glass nav with opaque fallback. No public prices.

## P01 Home — /
Desktop layout (top to bottom):
```text
[Glass header]
[Hero copy + quote CTA | aviation image]
[Trip form: route | dates | travellers]
[Verified trust strip]
[Domestic routes | International routes]
[Offer ticket | Offer ticket | Offer ticket]
[Group travel image | group CTA]
[Why choose us / three-step journey]
[Approved testimonials] [FAQ preview]
[Contact channels] [Footer]
```
Mobile: Hero copy and still image → stacked trip form → trust → route cards → offers → groups → benefits/process → testimonials → FAQ → contact.
Interaction: Primary quote CTA jumps to #inquiry; route cards prefill approved airport codes. Hero reveal once, restrained 3D route cards on fine pointers.

## P02 About Us — /about
Desktop layout (top to bottom):
```text
[Header / title]
[Agency story | approved team photo]
[Verified credentials and service principles]
[How we assist travellers]
[Contact CTA] [Footer]
```
Mobile: Title → story → image → credentials → service principles → contact.
Interaction: No invented awards, accreditation or years in business. Editorial image reveal only.

## P03 Flight Tickets — /flights
Desktop layout (top to bottom):
```text
[Header / breadcrumb / title]
[Trip form (step 1/2) | quotation explanation]
[Domestic routes | International routes]
[How inquiry works]
[Flight FAQs] [Contact] [Footer]
```
Mobile: Title → trip form → quotation explanation → route links → process → FAQs → contact.
Interaction: Canonical shared #inquiry. No live fares or account required.

## P04 Domestic Flights — /flights/domestic
Desktop layout (top to bottom):
```text
[Header / breadcrumb]
[Domestic headline | regional image]
[Optional route filter]
[Route card | Route card | Route card]
[Route information / inquiry CTA]
[FAQ] [Footer]
```
Mobile: Title → image → optional filter → single column cards → quote CTA → FAQ.
Interaction: Approved domestic routes only. Cards show origin/destination and quote action, not price or availability. CSS depth on desktop only.

## P05 International Flights — /flights/international
Desktop layout (top to bottom):
```text
[Header / breadcrumb]
[International headline | destination image]
[Optional region filter]
[Featured destination | secondary destinations]
[Route card | Route card | Route card]
[Inquiry guidance] [Footer]
```
Mobile: Title → image → filter if useful → featured and stacked cards → guidance.
Interaction: Use original licensed photography; no visa or fare promises. Same prefill contract as domestic.

## P06 Special Offers — /offers
Desktop layout (top to bottom):
```text
[Header / title / private quote explanation]
[Boarding pass offer | Boarding pass offer]
[Offer conditions and quote actions]
[Contact CTA] [Footer]
```
Mobile: Title → explanation → ticket cards with conditions → contact.
Interaction: Only approved published offers; hide expired offers; empty state links to inquiry. No prices, fake countdowns or invented scarcity.

## P07 Group Bookings — /group-bookings
Desktop layout (top to bottom):
```text
[Header / group travel hero]
[Group inquiry | how we help]
[Process and approved group categories]
[Group FAQs / contact] [Footer]
```
Mobile: Hero → group form → assistance → process → FAQs → contact.
Interaction: Shared inquiry variant with group size, route, dates, contact; no passenger documents at lead stage.

## P08 Contact Us — /contact
Desktop layout (top to bottom):
```text
[Header / title]
[Inquiry/contact form | phone / WhatsApp / email]
[Approved address and opening hours | map embed]
[Social links] [Footer]
```
Mobile: Title → channel links → form → address/hours → lazy map → social links.
Interaction: Use approved contact details only; contact form routes to shared inquiry or approved contact workflow. Map fallback text/link; no invented office location.

## P09 FAQs — /faq
Desktop layout (top to bottom):
```text
[Header / title]
[Topic navigation | accessible disclosure list]
[Still need help? Quote / WhatsApp / phone]
[Footer]
```
Mobile: Title → topic anchors → disclosures → support links.
Interaction: Questions cover private quotes, dates, groups, inquiry versus booking and agency contact. Answers require approval; no unverified cancellation or baggage policy.

## Shared inquiry wireframe
```text
Step 1 of 2 — Trip details
[One-way / Round-trip]
[From airport] [Swap] [To airport]
[Departure date] [Return date if round-trip]
[Passenger count] [Travel class]
[Continue]
Step 2 of 2 — Contact and review
[Trip summary] [Edit trip]
[Name] [Phone] [Email]
[Privacy notice] [Back] [Request a flight quote]
```
Desktop: route/date controls inline where space permits; contact form and summary side by side. Mobile: single column, full-width action, no sticky obstruction. Keyboard-accessible airport suggestions, native date fallback; visible labels and validation. Preserve entered values in memory on errors. Loading disables duplicate submission; retry uses idempotency; success shows reference only after persistence and clarifies not a booking. Error summary focuses correctly, field errors associated, success announced. No PII in URL/storage. Group size and contact required as appropriate; exact limits subject to confirmation.

## Responsive and motion checks
At 320, 375, 768, 1024, 1440 widths verify no overflow, legible text, stable image dimensions, focus, drawer, touch targets, CTA and form usability. Desktop destination tilt 5–8 degrees max; mobile static equivalent. Hero 400–650ms, microinteractions 120–200ms, page transitions 200–350ms progressive enhancement. Reduced motion disables decorative effects. Native scroll default. Optional globe excluded from baseline wireframes. No dependency installation or visual skill execution yet.
## Documentation acceptance
All P01–P09 canonical routes mapped with desktop/mobile hierarchy, CTA and interaction notes; shared inquiry states and responsive criteria documented. Actual visual mockups, screen reader testing, performance checks and client review remain pending. No application, purchases or deployment authorized. Next Task 08 admin dashboard wireframes.
