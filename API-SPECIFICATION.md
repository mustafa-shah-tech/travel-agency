# API endpoint specification — Task 10
2026-12-14 | Proposed contract, documentation only | Client approval pending.
Basis: DATABASE-SCHEMA.md, ADMIN-WIREFRAMES.md, PRD.md, TECH-STACK.md.

## Transport and conventions
Same-origin HTTPS JSON REST under /api/v1. All paths below relative to this prefix. Express validates strict schemas, rejects unknown write fields, caps body sizes, parameterizes SQL. UTF-8 JSON; identifiers are strings, UTC ISO 8601 timestamps and YYYY-MM-DD travel dates. Stable machine codes in snake_case, camelCase JSON fields. Successful JSON response {data: ..., meta: ...}; error {error: {code, message, fields?: [{field, code, message}], requestId}}. No stack traces, raw SQL, echoed secrets or PII in errors/logs. Generate request IDs server-side. 200 read/update, 201 create, 204 logout where no body, 400 malformed, 401 unauthenticated, 403 forbidden/CSRF, 404 missing or hidden record, 409 conflict/invalid transition, 413 size, 415 media type, 422 validation, 429 throttled (Retry-After), 503 temporary unavailable. Private responses Cache-Control: no-store. Public published content may use bounded cache with invalidation; no shared caching for sessions, inquiries or admin. No cross-origin access by default. Limit page size 1–100 (default 25); cursor based on deterministic sort and ID, opaque and validated. Allowlist sort and filter keys. Use body-based POST search for names, email/phone, not URLs. No public lookup of inquiry reference.

## Public endpoints
| Method | Path | Purpose |
|---|---|---|
| GET | /public/airports?q=&limit= | Active airport suggestions; min query length 2, max 60; default 10/max 20; code, city, name, country only |
| GET | /public/routes | Published curated routes, domestic/international filter, paginated |
| GET | /public/destinations | Published destinations, title/slug/airport/approved image and alt text |
| GET | /public/offers | Published valid offers, conditions and optional route; never price or inventory |
| GET | /public/testimonials | Approved consented published reviews |
| GET | /public/content/:pageKey | Allowlisted page and published sections only; no drafts |
| GET | /public/settings | Approved contact/social/map projection and allowed public form configuration |
| POST | /public/inquiries | Individual/group inquiry and contact details; durable persistence before response |

Public filters must not disclose unpublished route IDs, raw database settings or private fields. No live fares, payment, ticket issuance, account signup or public booking endpoints. Contact form uses inquiry pipeline if flight-related; separate general message handling requires approval. WhatsApp, phone, email links do not create inquiries.

### Inquiry request contract
Header Idempotency-Key: high-entropy random value generated once per logical submission, reused on network retry. Proposed length 16–128 ASCII characters, expiry policy pending. JSON:
```json
{
  "inquiryType": "individual",
  "tripType": "round_trip",
  "originAirportCode": "ISB",
  "destinationAirportCode": "DXB",
  "departureDate": "2027-03-10",
  "returnDate": "2027-03-20",
  "passengerCount": 2,
  "travelClass": "economy",
  "contact": {"name": "Example Traveller", "phone": "+920000000000", "email": "example@example.invalid"}
}
```
Synthetic illustration, not real customer or verified route. Group variant uses inquiryType group and passengerCount as group size. Validate active airports, distinct origin/destination, departure not before agency local date, return >= departure for round trip and null/omitted for one way, positive integer passenger count within approved limit, class allowlist (proposed economy/premium_economy/business/first), name <=120, phone <=32, email <=254; required contact policy pending. Normalize consistently; no passport, quote or payment fields. Server assigns source website and status new; reject client-supplied status/source/actor.
201 response {data:{reference:"<opaque reference>",status:"new",receivedAt:"<UTC timestamp>"}}; UI explains inquiry received, not confirmed booking. Same key and canonical payload within retention returns identical logical receipt (200 replay); different payload 409 IDEMPOTENCY_CONFLICT. Atomic customer/inquiry/history/outbox/idempotency transaction; unique-key race rolls back losing transaction, then resolves committed mapping. No response success before commit. Notification failure does not erase inquiry. Rate limit by appropriate trusted network and abuse signals; public endpoint origin checks and no cross-origin credentials, honeypot optional; no mandatory account. Expired key behavior and retention to confirm.

## Authentication
| Method | Path | Contract |
|---|---|---|
| POST | /auth/login | email/password; generic invalid-credentials error; rotate session; return safe admin profile and CSRF token |
| GET | /auth/session | current safe profile, permissions and CSRF token; 401 if expired |
| POST | /auth/logout | authenticated CSRF-protected revocation; clear cookie; 204 |
Secure HttpOnly SameSite cookie, HTTPS only; server stores session token hash. CSRF token and Origin checks for authenticated writes, login origin protection, throttled login, no localStorage tokens. Session expiration/recovery/MFA/roles defined in Task 11. No public registration. All /admin endpoints require server-side session and permission checks per object/action. Permission names below are conceptual, not final roles.

## Admin operational endpoints
| Method | Path | Permission / purpose |
|---|---|---|
| GET | /admin/inquiries | inquiries.read; status/source/date/route filters, cursor, safe summary |
| POST | /admin/inquiries/search | inquiries.read; bounded private search body, same list projection |
| GET | /admin/inquiries/:id | inquiries.read; trip, authorized contact, status, version |
| GET | /admin/inquiries/:id/history | inquiries.read; chronological paginated status/contact history |
| POST | /admin/inquiries/:id/transitions | inquiries.write; expectedVersion, newStatus, contactChannel when genuinely contacted |
| POST | /admin/inquiries/:id/contacts | inquiries.write; genuine contact event, channel, idempotent request token; backdating not default |
| GET | /admin/customers | customers.read; paginated safe summaries |
| POST | /admin/customers/search | customers.read; private search |
| GET | /admin/customers/:id | customers.read; authorized details |
| PATCH | /admin/customers/:id | customers.write; approved contact fields and expectedVersion |
| GET | /admin/customers/:id/inquiries | customers.read + inquiries.read; paginated history |
| GET | /admin/customers/:id/bookings | customers.read + bookings.read |
| GET | /admin/bookings | bookings.read; status, created date, departure-date range |
| GET | /admin/bookings/:id | bookings.read; linked inquiry, itinerary, status, version |
| POST | /admin/bookings | bookings.write; inquiryId, expectedInquiryVersion, approved itinerary fields; only eligible inquiry |
| PATCH | /admin/bookings/:id | bookings.write; approved itinerary changes, expectedVersion |
| POST | /admin/bookings/:id/transitions | bookings.write; expectedVersion, newStatus |
| GET | /admin/bookings/:id/history | bookings.read; chronological history |
No generic status PATCH, bulk deletion or public record access. Transition updates and audit/history atomic; stale version 409 VERSION_CONFLICT, invalid transition 409 INVALID_TRANSITION. Same target status retry no duplicate history; dedicated contact event dedupe requires approved schema extension or transactional request ledger before enabling endpoint; transition contact event can be recorded atomically in existing schema. Booking uniqueness proposed one per inquiry; duplicate create 409 BOOKING_EXISTS with safe authorized existing reference. Booking and inquiry statuses are independent; cancellation/reopening and exact booking transition matrix pending. No implicit confirmation of ticket issuance.

## CMS and settings
For each resource destinations, routes, offers, testimonials: GET /admin/{resource}, GET /admin/{resource}/:id, POST /admin/{resource}, PATCH /admin/{resource}/:id, POST /admin/{resource}/:id/publish, POST /admin/{resource}/:id/unpublish. Require content.read/write/publish permission as appropriate. Create drafts, validate allowlisted fields, require expectedVersion on edits/publication. Existing schema has single row for these resources: editing published content must either explicitly update live after validation/confirmation or unpublish first; separate concurrent draft/published versions require schema extension before promising preview isolation. Validate testimonial consent, route endpoints, offer validity, media references/alt text; never public price or private data.
GET /admin/content/:pageKey; PUT /admin/content/:pageKey/:sectionKey/draft; POST /admin/content/:pageKey/:sectionKey/publish; POST /admin/content/:pageKey/:sectionKey/unpublish. Typed payload per section; draft never returned publicly. Version checks, audit and publication snapshot atomic. SSR/cache/rebuild activation must be verified; distinguish saved from actually live. GET /admin/settings and PATCH /admin/settings (settings permission); per-key version and allowlist, no SMTP secrets. No unrestricted HTML or file upload; media upload conditional on approval and safe storage.

## Dashboard and notifications
GET /admin/dashboard?from=YYYY-MM-DD&to=YYYY-MM-DD : dashboard.read, inclusive local calendar dates, default 30 days, max proposed 366 days. Return one consistent snapshot with timezone, asOf, period, statusCounts, customerRecordsCreated, bookingsCreated, responseTime {medianSeconds|null, contactedCount, pendingCount}, inquiryTrend [{period,count}], conversion {stages,confirmedRate|null}, topRoutes, sources, bookingTrend. Use exact definitions in ADMIN-WIREFRAMES.md and DATABASE-SCHEMA.md; percentages 0–100 with explicit units, counts integer; no fake zeros on unavailable data. Permission-filter aggregates and drilldowns consistently. GET /admin/dashboard/upcoming?days=30 and GET /admin/dashboard/activity?limit=20 for separate upcoming/authorized activity. No PII in analytics series; upcoming/detail views require booking permission. GET /admin/notifications/failures; POST /admin/notifications/:id/retry (notification.manage, provider capability verified), queue only, no synchronous send guarantee. Retry respects leases and attempts; return queued state, never promise exactly-once SMTP.
Optional, not approved: POST /admin/inquiries (manual entry), notes, staff assignment, GET /admin/reports, POST /admin/exports (scoped, bounded, audited CSV with formula injection mitigation), global search, notifications center, media upload, staff/account management. Do not implement until scope and schema/security contracts agreed.

## Security and operational verification
Strict allowlists for response DTOs, no raw rows; object-level authorization, CSRF, session rotation/revocation, rate limits, bounded queries, secure headers, no private browser caches, no PII in logs or URLs. Audit actor/action/entity and safe metadata; use transactional history/outbox. Public content cache invalidation after approved publishing. Service health internal only, minimal readiness response if needed, no database/secret details.
After approval create machine-readable OpenAPI contract with exact schemas, permissions, status codes and examples; contract tests for all endpoints, authentication and CSRF, IDOR, invalid inputs, retry races, version conflicts, pagination, permission-filtered analytics, publication isolation, SMTP failure and no public leakage. No executable API, dependencies or runtime tests now. Open policies from Task 09 remain unresolved; Task 11 specifies authentication/security. Client approval gate unchanged.
