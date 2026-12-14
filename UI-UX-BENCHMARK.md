# Pakistan travel UI/UX benchmark — Task 04 research draft
Date: 2026-12-14. Pre-approval documentation only.

## Method and limitations
Reviewed public indexed page content of 13 Pakistani travel businesses/platforms, plus historical third-party Sastaticket and Bookme screenshots. This is a qualitative feature and information-architecture benchmark, not a current rendered desktop/mobile audit. No measured performance, animation, accessibility, conversion or usability results. Search images may be historical or illustrative. Visual design choices below are original proposals, not verified competitor visual properties.

## Reference matrix
| Reference | Observed public pattern | Adopt/adapt |
|---|---|---|
| https://cms.sastaticket.pk/ | Service navigation, airline categories, support channels | Focused flight navigation, accessible support |
| https://bookme.pk/ | Service categories, trust and payment information | Clear service grouping; no payment promises |
| https://travelian.pk/ | Route shortcuts, stepwise process, group ticketing | Prefilled route inquiries, clear customer journey |
| https://travelwithazm.com/ | Written quotations, direct contact, group desk, trust information | Quote-first workflow, verified trust proof |
| https://groups.sajidtravels.pk/ | Wholesale group tickets, popular sectors, office hours | Dedicated group inquiries, verified hours; no live inventory |
| https://airways.pk/about | No account required, staff-assisted ticket issuance | Guest inquiries, explain staff follow-up |
| https://alzohraint.com/ | Corporate positioning, credentials and service proof | Verified credentials, professional business presentation |
| https://www.traveloperations.pk/ | Editorial service headings, consultation CTA | Service storytelling and consultation entry |
| https://gerrys.com.pk/travel-holidays/ | Structured corporate services | Organized services; no unrelated offerings |
| https://www.aromatravel.com/ | Destination collections and testimonials | Curated destination imagery, genuine reviews, no prices |
| https://www.faremakers.com/about-us/ | Consultant and office assistance | Human support, approved contact information |
| https://chaqontours.com/ | Experience narratives, custom planning and travel filters | Destination storytelling, simple filters |
| https://luxe.imusafir.pk/ | Curated collections, personalized travel descriptions | Restrained editorial voice and photography |

## Original design direction: Cinematic Aviation
Editorial layout and aviation photography; solid high-contrast forms; restrained frosted/liquid-glass accents for navigation and small overlays only; lightweight CSS perspective cards on pointer-capable devices. Proposed palette midnight #081C2C, ocean #006D77, champagne #D6AD72, cloud #F5F7FA, white #FFFFFF; subject to brand and contrast verification. No generic gradients, repetitive card grids, fabricated reviews, borrowed competitor assets or invented airline partnerships.

## Homepage sequence
1. Transparent-to-solid navigation with quote CTA.
2. Cinematic aviation hero with immediate usable inquiry panel, no blocking loader.
3. Verified trust strip, only if client supplies evidence.
4. Popular routes with airport codes, image-led cards, domestic/international filters and prefilled quote links.
5. Special offers as boarding-pass-inspired layouts, no public prices.
6. Three-step process: request, receive private quote, confirm with agency.
7. Group booking feature and tailored inquiry.
8. Human support/agency story, genuine testimonials, FAQ.
9. Contact, map (if approved), footer and mobile contact CTA.

## Interaction proposal
City/airport autocomplete from approved dataset; swap route, date validation, passenger/class controls, progressive contact step, accessible error handling and confirmation only after persistence. Guest flow; no live search or prices. Desktop subtle card tilt, staggered reveals, image masks, restrained parallax and page transitions; touch fallback, reduced-motion support, no scroll hijacking. Optional SVG route visualization only if useful; WebGL globe deferred. Keep form and admin UI stable, solid and accessible. Use responsive imagery, lazy load below fold, avoid overlapping animation libraries; evaluate GSAP/ScrollTrigger, CSS and native transitions during stack selection. Performance targets from PRD; no measurements yet.

## Admin direction
Productivity-first sidebar, status filters, searchable data tables, inquiry detail panel, history and responsive layouts. No decorative 3D or glass on data-heavy screens.

## Outstanding
Current live rendered desktop/mobile inspection, design mockups, brand decisions, contrast checks, skill installation/execution (UI/UX Pro Max and Unslop), design acceptance and final specification are pending. Do not mark Task 04 complete until agreed deliverables are verified. No implementation, purchases or deployment before client approval.
