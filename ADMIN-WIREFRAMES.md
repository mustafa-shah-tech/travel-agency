# Admin dashboard wireframes — Task 08
Date: 2026-12-14 | Premium Classic Operations Dashboard | Proposed documentation only; client approval pending.

## Design direction
A premium, classic business control center for non-technical agency staff. Light-first, ivory/soft gray canvas, midnight navy #081C2C navigation, white surfaces, ocean #006D77 primary actions, muted gold #D6AD72 decorative highlights. Manrope headings and DM Sans body, tabular numerals, 8px spacing rhythm, 12–16px panel radius, thin borders, restrained shadows. Status colors distinct from brand; text/icon accompany every color. No heavy 3D or glass on data surfaces, no excessive animation. Use consistent chart axes, legends, units and accessible data tables.

## Desktop shell
```text
[Agency mark | Workspace] [Breadcrumb / page title] [Search] [Updates] [Profile]
[Sidebar 240px] | [Page heading / short guidance] [Date range] [Primary action]
 Operations     | [Content: 12-column grid]
  Overview      |
  Inquiries     |
  Customers     |
  Bookings      |
 Website        |
  Destinations  |
  Offers        |
  Testimonials  |
  Content / FAQs|
 Insights       |
  Reports*      |
 Settings       |
```
*Reports, global search, notifications, exports, manual inquiry entry and staff assignment are proposed enhancements to confirm, not an approved scope expansion. Overview analytics uses existing inquiry/booking data. Sidebar collapses to icon rail on tablet where practical, with labels/tooltips; accessible modal drawer on phones. Profile supports secure logout. Settings restricted to authorized administrators. No public navigation to admin.

## A01 Login — /admin/login
Centered brand mark, concise heading, email/username and password, password visibility, submit, approved recovery path. Generic errors, accessible labels, loading and session-expired states. No public registration; MFA/recovery policy in Task 11. Never put credentials in logs.

## A02 Overview — /admin
```text
[Overview] [Today / 7d / 30d / custom] [View new inquiries]
[Needs attention: new inquiries | upcoming departures | notification failures]
[New] [Contacted] [Quoted] [Confirmed]
[Cancelled] [Customers] [Bookings] [Median response time]
[Inquiry trend (8 columns)              | Status donut (4)]
[Conversion funnel (6) | Top requested routes (6)]
[Inquiry sources (6)   | Booking activity (6)]
[Recent inquiries / quick actions       | Upcoming departures]
[Recent activity / status timeline      | Operational alerts]
```
Default period proposed last 30 calendar days (agency timezone, proposed Asia/Karachi); label all-time metrics explicitly. Status cards link to matching filters. Needs-attention row is actionable; no fake alerts. Prioritize four primary KPIs, secondary metrics compact. Mobile: heading, range, attention, KPI grid, inquiry list, trend, then remaining graphs and activity. No horizontal page overflow.

## Analytics metric contract (proposed)
| Metric / visual | Definition and action |
|---|---|
| Status KPI / donut | Count unique inquiries created in selected period by current status (as of refresh); all five buckets sum to cohort total. Click to matching filtered list. |
| Customers | Unique customer records created in selected period; separate all-time total if useful. Never count repeated inquiries as new customers. |
| Bookings / activity | Count booking records created in period, grouped by date; use approved booking states, not inquiry counts. |
| Median response time | Median elapsed time from inquiry creation to first recorded staff contact among contacted cohort; exclude uncontacted and display sample size and pending count. No contact events means unavailable, not zero. |
| Inquiry trend | Daily counts for short ranges, weekly/monthly for longer ranges; missing complete days zero, missing data unavailable. |
| Conversion funnel | Distinct inquiries created in period that ever reached each stage by refresh; use status history, count once per stage, disclose skipped stages and cancellations. Never force monotonic chart if transition policy allows skips; use stage bars instead. Conversion = reached Confirmed / total cohort, denominator zero means N/A. |
| Top routes | Count inquiries grouped by normalized directed origin/destination; top 5 + other, with filters to underlying records. |
| Source breakdown | Website, WhatsApp, Phone, Email, Unknown/Other based on recorded intake source; click-to-chat alone never counts as inquiry. |
| Upcoming travel | Confirmed booking departures from current agency date onward, sorted ascending; date window labeled, separate from inquiry-created period. |
| Recent activity | Authorized, timestamped status/content events; do not display secrets or unnecessary PII. |
Date boundaries in agency timezone converted to UTC for storage/query; distinguish date-only travel dates from timestamps. Provide last refresh time, loading, empty, error, partial and stale states. No fabricated growth, revenue, profit, fare or real-time airline availability metrics. Comparative deltas optional and only for equivalent periods. Accessible table alternatives, keyboard-operable drilldowns, no tooltip-only values. Candidate chart library Recharts or lightweight SVG subject to license, accessibility, bundle review; no packages installed.

## A03 Inquiries — /admin/inquiries
Desktop: page heading, optional authorized New inquiry button, search, date/status/source filters, clear filters, count, table, pagination. Columns: reference, customer, route, departure, passengers/class, source, status, created date, actions. Phone/email in protected detail or optional columns. Default newest first; server-side sorting/pagination; avoid sending PII in URL or logs (reference filter may use opaque non-sensitive ID only). Mobile list cards: reference, name, route, travel date, status, open detail. Contact action opens approved channel; does not imply contact completed. CSV proposed, restricted and audited; mitigate spreadsheet formula injection.
Detail /admin/inquiries/:id: header reference/status, trip summary, customer contact, notes (proposed), chronological history and permitted transitions. Status New/Contacted/Quoted/Confirmed/Cancelled; normal flow New → Contacted → Quoted → Confirmed. Cancellation/reopening policy unconfirmed; only server-authorized actions visible, confirmation for destructive changes, optimistic updates only with reconciliation or wait for persisted result. Capture actor/time/previous/new state transactionally; no silent mutation. On confirmation offer booking workflow; do not claim ticket issuance, and avoid duplicate bookings. Private quotation amount/document storage not approved.

## A04 Customers — /admin/customers
Searchable paginated list with name, masked contact where practical, inquiry/booking counts, last activity. Detail /admin/customers/:id: contact details, inquiry history, booking history, permitted edit and contact action. Deduplication/merge policy pending; no automatic merging on name or shared phone. Retention and deletion subject to client policy; default no permanent delete.

## A05 Bookings — /admin/bookings
Upcoming departures and status filters, list with booking reference, customer, linked inquiry, route, departure/return, passenger count, booking status. Detail /admin/bookings/:id: trip, customer, authorized status changes, history and optional notes. Booking lifecycle/fields still to be agreed; no implied PNR, airline API, payment or ticket issuing. Travel dates can be filtered separately from record creation. Confirm action only after agency verification.

## A06 Website management
Destinations (/admin/destinations): image thumbnail, route/origin/destination, display order, draft/published, edit/preview. Offers (/admin/offers): boarding-pass preview, approved conditions, validity and publish status; no public price fields, hide expired offers. Testimonials (/admin/testimonials): approved authentic review, consent and publish controls; no fake reviews. Content (/admin/content): sections for homepage, About, FAQs, contact details and approved social links; draft/preview/publish with validation, unsaved-change warning and explicit confirmation for publish. Image upload only if approved; alt text, rights and size/type checks. Show success only after saved/published; content delivery/rendering must update correctly.

## A07 Reports — proposed /admin/reports
Date range and clear metric definitions; inquiry trends, conversion, source, routes, customer growth and booking activity. Reuse overview aggregate contracts. Filterable accessible tables and scoped exports if approved. No revenue/accounting dashboard. Report access separate permission if roles introduced.

## A08 Settings — /admin/settings
Approved business contact, timezone, user/session settings, notification preferences and account security. Staff roles, account management, audit screen and recovery details to be confirmed in Task 11. Show email delivery failures with authorized retry only if infrastructure permits. Never render credentials or SMTP passwords. Global search/notification menu, if approved, scoped by permission and rate limits; no sensitive values in browser history, caches or telemetry.

## Interaction and responsive standards
Desktop at 1440: sidebar + topbar + 12-column content; tablet 768–1024: rail/drawer + 8-column content, two-column chart layout only if readable; phones 320–767: 4-column single content flow, two KPI cards only if legible, list/detail patterns and stacked chart tables. Min 44px touch target goal, keyboard focus, skip link, meaningful headings, accessible dialogs with focus restore, text labels on statuses. Motion 120–200ms hover/focus, 180–250ms panels, one short chart reveal optional; reduced motion disables decorative counters and chart motion. No blocking loaders, skeleton dimensions stable, no fake numbers. Clear zero vs unavailable vs permission denied. Preserve filters in safe state, avoid localStorage PII, clear private state at logout; session expiry prompts safe re-login. Error messages actionable and unsaved edits protected.

## Verification and scope
After approval: test representative desktop/tablet/mobile, keyboard and screen reader flows, chart math against synthetic known datasets, timezone boundaries, repeated transitions, zero denominator, incomplete source, authorization for every endpoint and export, notification failure, empty/error states, duplicate booking prevention, publish consistency and low-end performance. UI/UX Pro Max, Unslop and Humanizer reviews planned but not executed. Text wireframes only; no rendered mockups or implementation. Client must approve optional reports/search/notifications/export/manual entry, staffing, status policies, retention and exact branding before scope lock. Task 09 database design must account for status history and aggregate metrics without exposing private data.
