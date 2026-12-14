# Product Requirements Document
Version: 0.1 | Date: 2026-12-14 | Status: Draft, awaiting client approval

## 1. Purpose and scope
A responsive travel agency website for a business purchasing flight tickets in bulk and offering private quotations for domestic and international travel. The website is a lead-generation and staff-operated inquiry/booking management system, not a real-time booking engine. No public ticket prices. This document describes proposed requirements, not an approved contract.

## 2. Users and outcomes
- Visitors: discover routes and offers, submit inquiries, contact the agency.
- Agency staff: capture, contact, quote and track inquiries; maintain customer and booking records.
- Authorized administrators: manage public content and staff access (staff roles to be confirmed).
- Success measures: successful inquiry capture, response time, conversion to confirmed booking, mobile usability; targets to be agreed.

## 3. Public website
| ID | Page | Required content/function |
|---|---|---|
| P01 | Home | Hero, inquiry form, popular destinations/routes, special offers, why choose us, testimonials, contact and WhatsApp |
| P02 | About Us | Agency introduction and approved trust information |
| P03 | Flight Tickets | Inquiry entry point and explanation of private quotation process |
| P04 | Domestic Flights | Domestic routes and inquiry links |
| P05 | International Flights | International routes and inquiry links |
| P06 | Special Offers | Published offers without prices; inquiry CTA |
| P07 | Group Bookings | Group travel information and inquiry CTA |
| P08 | Contact Us | Contact form/channel links, phone, email, WhatsApp, map |
| P09 | FAQs | Approved questions and answers |

Global: responsive navigation, footer, floating WhatsApp button, social links, accessible forms, loading/error states. Publish only approved content; never invent testimonials or agency credentials.

## 4. Flight inquiry (FR01)
Required data: departure city, destination, one-way/round-trip, departure date, return date (round-trip only), passenger count, travel class, name, phone, email. Exact required/optional contact rules, class options, passenger maximum and timezone to be confirmed.
Proposed validation: distinct origin/destination, departure not in past, return not before departure, positive integer passenger count, valid contact formats. Server revalidates all input; retain form values on recoverable failures. Rate-limit abuse and prevent duplicate retry submissions. Store successfully before confirming receipt or queuing agency notification. Provide a reference and explain that submission is not a reservation or confirmed fare.

## 5. Inquiry management (FR02)
Website submission creates New inquiry. Staff may contact customer, provide a private quote and record outcomes. Required statuses: New, Contacted, Quoted, Confirmed, Cancelled. Proposed normal progression New → Contacted → Quoted → Confirmed; cancellation and reopening rules to be confirmed. Every transition records actor, timestamp and previous/new status. Staff can view customer contact information and inquiry history; filters/search and pagination proposed. No public inquiry listing or customer data. WhatsApp/phone/email inquiries may be manually entered by staff if approved; clicking WhatsApp alone does not create an inquiry.

## 6. Admin dashboard (FR03)
- Secure login/logout and authorized server-side access.
- Overview of inquiry and booking status counts.
- View/manage inquiries, customer records and history.
- Manage bookings and booking statuses; booking lifecycle and fields require client confirmation.
- Add/edit destinations, routes, offers, testimonials and public page content; proposed draft/published controls.
- Private quotation workflow: staff communicates directly; whether to store amounts or quote documents internally is unresolved.
- Proposed audit records for important changes and data export subject to access controls.
- Avoid permanent deletion by default; retention/deletion policy to be approved.

## 7. Integrations (FR04)
Website form, click-to-chat WhatsApp, click-to-call phone, email and agency email notifications are baseline. Maps embed and social links use approved business details. Email delivery failures must not lose inquiries; propose retry and visibility to staff. Automated WhatsApp Business API, live flight search/booking API and online payments are excluded unless separately approved and quoted. No API subscriptions or accounts created in preparation phase.

## 8. Non-functional requirements
- Responsive on mobile, tablet and desktop; keyboard access, labels, visible focus, readable contrast; WCAG 2.2 AA as proposed target.
- SEO: crawlable public pages, unique metadata, canonical links, sitemap, robots rules, truthful structured data where appropriate; admin excluded from indexing but protected by authentication.
- Performance: optimized responsive imagery, limited client-side scripts; proposed mobile targets LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 at 75th percentile when sufficient field data exists.
- Security: HTTPS, secure password hashing/session handling, authorization for each admin endpoint, CSRF protection where applicable, parameterized queries, input validation, rate limiting, secret isolation and dependency review.
- Privacy: collect minimum personal data, display privacy notice, agree consent/retention requirements, restrict access and avoid logging secrets or sensitive contact details.
- Reliability: automated backups and tested restore; proposed daily backups, recovery targets and retention to be verified with provider/client. Notification errors isolated from inquiry persistence.
- Compatibility: supported current browsers; test representative mobile devices and slow connections.

## 9. Proposed technical and hosting plan
React/Vite, Tailwind, Express and MySQL-compatible database are candidates, not final selections. Confirm SEO rendering approach, Node runtime, resource limits, database access, TLS, SMTP, backup restoration and deployment permissions before selection. HosterPK is a candidate only; no purchase. Maintain private credentials and synthetic test fixtures. Domain (.com preferred, .pk/.com.pk alternatives), ownership, hosting model, renewal and support costs must be approved privately. Commercial quotation includes development, domain, annual hosting, SSL, backend/database, integrations, backup/security and maintenance as separate items.

## 10. Acceptance criteria
| ID | Pass condition |
|---|---|
| AC01 | All nine pages render and navigate on mobile/tablet/desktop; approved content only |
| AC02 | Valid inquiry persists and receives reference; invalid input rejected on server |
| AC03 | One-way/round-trip date behavior and retry deduplication tested |
| AC04 | Staff can manage inquiry status and view history; unauthorized access denied |
| AC05 | Authorized staff can manage customers, bookings, destinations, offers, testimonials and content |
| AC06 | No public ticket prices, private quotes, customer records or secrets exposed |
| AC07 | WhatsApp, phone, email, map and social links work with approved contact details |
| AC08 | Email notification succeeds or failure is observable/recoverable without data loss |
| AC09 | SEO, accessibility, performance, security and browser checks recorded |
| AC10 | Backup restore and deployment smoke tests pass; client accepts handover |

## 11. Handover
Provide agreed source access, admin training, deployment/recovery documentation, database export, secure credential transfer, ownership/renewal information and agreed support terms. Client signs off before production launch.

## 12. Open questions and approval
Agency name/branding, logo/photos/content, routes, contact details, staff roles, quote and booking fields, cancellation/reopening rules, data retention, hosting ownership, domain availability, budget, support, timeline, acceptance sign-off and optional integrations remain unconfirmed. Use synthetic examples only. Record explicit approval in DECISIONS.md and HANDOVER.md before any implementation. This public repository must not contain confidential client or commercial details.
