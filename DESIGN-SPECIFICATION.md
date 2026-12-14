# Global UI/UX benchmark and final design direction
2026-12-14 | Task 04 | Planning baseline; client approval pending.

## Evidence and limitations
This extends UI-UX-BENCHMARK.md and COMPETITOR-RESEARCH.md. Public website content and design case studies were reviewed; no complete live rendered desktop/mobile audit, interaction testing, speed comparison or statistical ranking was performed. International examples represent several business models, not an exhaustive worldwide census.

| Reference | Evidence and feature | Adopt / exclude |
|---|---|---|
| [Black Tomato](https://www.blacktomato.com/) / [design case study](https://arciesdigital.com/case-black-tomato) | UK luxury agency; full-width imagery, editorial discovery, enquiry placements | Cinematic art direction and contextual CTAs; no copied layouts/assets |
| [Scott Dunn](https://www.scottdunn.com/) | UK/global agency; four stages from enquiry through specialist, proposal and confirmation | Explain inquiry-to-confirmation journey |
| [Audley Travel](https://www.audleytravel.com/contact-us) | UK; separate trip and contact fields, callback preferences | Two-stage inquiry; optional callback preference subject to scope |
| [Flight Centre](https://www.flightcentre.com.au/about-us) | Australia/global; travel experts and office network | Human assistance, authentic business credentials |
| [Trailfinders](https://www.trailfinders.com/tta/flights) | UK; flexible itineraries and consultant guidance | Clear route and service explanations; no public fares |
| [Google Flights](https://support.google.com/travel/answer/2475306) | US/global platform; airport, trip type, cabin, passenger and calendar controls | Accessible airport autocomplete, swap, date range, traveller controls; no fare engine |
| [Skyscanner](https://www.skyscanner.net/flights/advice/skyscanner-everywhere-search-how-to-find-flights-to-anywhere-in-the-world) | UK/global; destination discovery and flexible dates | Curated agency-managed route discovery; optional flexibility preference; no price alerts or live availability |

Local synthesis: Travelian route cards, AZM private quotes, Sajid group inquiries, Bookme form hierarchy, Gerry's corporate trust and other references in existing benchmark. Preserve local customer needs: Pakistani airport codes, +92-friendly phone entry (international numbers accepted), WhatsApp, readable mobile design and practical contact channels. Never assume brand claims, destinations or testimonials are verified.

## Final proposed design: Cinematic Aviation Pro
Character: calm, precise, welcoming. World: airport window light, route charts, boarding passes. Signature: restrained dashed flight path and perforated ticket edge on offer cards. Two expressive moments: aviation hero and destination photography. Everything else quiet and legible.
Primary: editorial cinematic layout with solid, accessible form surfaces. Secondary: selective frosted/liquid-glass-inspired navigation only, with opaque fallback; no promise of native Apple refraction. CSS perspective depth for destination cards only on fine pointers; static touch/reduced-motion equivalent. No ubiquitous glass, animated cursors, fake loading, generic gradients, glowing blobs or forced scroll.
Provisional palette: ink #081C2C, ocean #006D77, warm gold #D6AD72 (decorative on dark), cloud #F5F7FA, white #FFFFFF. Use dark ink for text on light surfaces; test every contrast/state. Manrope headings, DM Sans body, system fallback; verify font licenses and subset. 4/8 spacing scale; 16–24px card radii, restrained shadow; desktop max width 1280px, 12 columns, tablet 8, mobile 4. Public light-first with dark cinematic sections; full dark theme optional after scope review. Client branding supersedes provisional tokens.

## Page composition
Home: accessible header, aviation hero with clear heading and primary Request a flight quote action, inquiry module above fold where feasible, verified trust strip, curated domestic/international routes, offers with ticket motif (no prices), group travel feature, three-step explanation, genuine testimonials, FAQ preview, contact/WhatsApp and footer.
Flight Tickets: inquiry module and process; Domestic/International: route grid with filters if warranted and prefilled form; Offers: conditions and request CTA, no public fares or fake urgency; Group: group size, route, dates and contact; About: real agency story and credentials; Contact: channels, approved map and hours; FAQs: accessible disclosure controls. No new core pages beyond PRD; privacy notice location to be agreed.

## Customer interaction specification
Form step 1: one-way/round-trip, origin/destination searchable city/airport, swap, departure/return calendar, passengers/class. Step 2: name, phone, email, review and submit. Optional preferences not baseline unless approved. Keyboard navigation, labels, inline errors and summary, native fallback, return field only for round trip; preserve inputs on failure. No mandatory account. Disable repeated submit while saving and support retry with idempotency. Show reference only after persistence; explicitly state inquiry is not confirmed booking. WhatsApp link opens messaging without silently creating a record. No public fares, live inventory, checkout or payment.
Mobile: stacked form, 44px target, no hover-dependent info, sticky quote CTA only when it does not obscure controls, accessible drawer, no horizontal overflow. Desktop: floating glass nav with contrast fallback and clear active state. Routes prefill relevant form values; preserve navigation focus.

## Motion and 3D
Interaction 120–200ms; disclosure 180–250ms; page transition 200–350ms; hero reveal 400–650ms once. Prefer opacity/transform and native scroll. Optional GSAP/ScrollTrigger for one or two meaningful cinematic reveals; Lenis only if native keyboard, anchor, history and reduced-motion behavior remain intact; no scroll hijack. CSS 3D cards max approximately 5–8deg tilt on fine pointer; no essential information hidden. Boarding-pass cards use stable geometry and CSS detail. Globe optional post-baseline, lazy-loaded with static map/list fallback; no Three.js by default. Native View Transitions progressive enhancement only. Stop animations offscreen, never animate all properties, no autoplay loops or preload blockers.

## Admin
Separate productivity-first design: neutral surfaces, clear sidebar, tables with filters/pagination, labeled status chips with text, inquiry detail and chronological history, accessible forms and confirmations. Mobile list/detail adaptation. No decorative 3D/glass, no invented analytics or customer records. Authorization remains server-side.

## Quality gates and external skills
Review UI/UX Pro Max documentation: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (design system, accessibility, responsive checks). Unslop by Damir Sokolovsky (@heydamir), CC BY 4.0, https://github.com/heydamir/unslop and its SKILL.md/signs reference: product-specific art direction, quiet chrome, purposeful motion, review spacing/color/icons/copy/type/layout/details/visuals/motion. Humanizer reference https://github.com/blader/humanizer for natural copy; verify before use. External skills are references only; not installed or executed. After approval inspect source/license, pin reviewed revision, execute in authorized environment and document evidence. No screen exists to audit yet.
Targets, not results: WCAG 2.2 AA, keyboard/focus/reduced motion, 320–1440+ responsive widths, Lighthouse mobile performance >=90 and accessibility/SEO >=95 as lab targets; field CWV LCP <=2.5s, INP <=200ms, CLS <=0.1 at p75 where data exists. Use responsive licensed images, AVIF/WebP, lazy below fold, no giant video, reserve dimensions, minimize JS; verify real-device low-end mobile. Check error/success/loading/empty states and screen reader announcements. Review desktop/mobile screenshots and motion before release. No copying competitor assets or claims.
## Decision and next step
Task 04 documentation baseline finalized for preparation, not client sign-off or verified implementation. Task 05 selects proposed stack after compatibility review; wireframes in Tasks 07–08. Visual testing and skill execution remain future acceptance activities. No implementation, purchases, deployment or confidential data authorized.
