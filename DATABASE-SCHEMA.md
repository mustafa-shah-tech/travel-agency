# Database schema design — Task 09
Date: 2026-12-14 | Proposed MariaDB relational model | Documentation only; client approval pending.
Sources: PRD.md, ARCHITECTURE.md, TECH-STACK.md, ADMIN-WIREFRAMES.md and SITEMAP-NAVIGATION.md.

## Conventions
Single agency, InnoDB, utf8mb4, explicit foreign keys, UTC DATETIME(6) for events, DATE for travel dates, agency timezone for reporting. BIGINT UNSIGNED internal primary keys unless noted; serialize as strings at API boundary to avoid JS precision loss. Random opaque public references with UNIQUE constraints; references are identifiers, not authorization. All mutable entities have created_at, updated_at and integer version for concurrent edits where applicable. Fields required unless marked nullable; maximum lengths below are proposed. Use strict SQL mode, parameterized queries and explicit transactions. Check actual MariaDB version and CHECK enforcement in Task 12; validate in API regardless. No executable SQL or migration created now.

## Logical entities and columns
| Entity | Fields (proposed) | Relationships and constraints |
|---|---|---|
| admins | id, login_email VARCHAR(254), password_hash VARCHAR(255), display_name VARCHAR(120), active BOOLEAN, created_at, updated_at | Unique normalized login; no plaintext password; role model pending Task 11 |
| admin_sessions | token_hash BINARY(32) PK, admin_id, created_at, expires_at, last_seen_at, revoked_at nullable | FK admins; expiry index; store only hash of high entropy session token; rotate/revoke |
| customers | id, name VARCHAR(120), phone VARCHAR(32), email VARCHAR(254), created_at, updated_at, version | Nonunique normalized contact indexes; no automatic merging on matching contact; contact nullability subject to approval |
| airports | id, iata_code CHAR(3), name VARCHAR(160), city VARCHAR(120), country_code CHAR(2), active BOOLEAN | Unique IATA code; approved/licensed dataset; inactive records remain referenced |
| inquiries | id, reference CHAR(26), customer_id, origin_airport_id, destination_airport_id, trip_type, departure_date DATE, return_date DATE nullable, passenger_count INT UNSIGNED, travel_class, inquiry_type, source, status, created_at, updated_at, version | Unique reference; FK customer and airports; distinct airports; positive passengers; return required only for round trip; status and source allowlists |
| inquiry_status_history | id, inquiry_id, previous_status nullable, new_status, actor_admin_id nullable, actor_kind, occurred_at | FK inquiry/admin; initial New event has no previous state, system actor; append-only under operational account |
| inquiry_contact_events | id, inquiry_id, actor_admin_id, channel, occurred_at, created_at | FK inquiry/admin; real recorded staff contact, not button click; enables response time; restrict backdating to approved policy |
| bookings | id, reference CHAR(26), inquiry_id, origin_airport_id, destination_airport_id, trip_type, departure_date DATE, return_date DATE nullable, passenger_count, travel_class, status, created_at, updated_at, version | Unique reference; proposed UNIQUE inquiry_id (one booking per inquiry pending scope confirmation); customer derived from inquiry; independent confirmed itinerary snapshot |
| booking_status_history | id, booking_id, previous_status nullable, new_status, actor_admin_id, occurred_at | FK booking/admin; append-only; booking status policy pending |
| destinations | id, slug VARCHAR(120), airport_id, title VARCHAR(160), description TEXT, image_path nullable, image_alt nullable, display_order INT, publish_status, published_at nullable, created_at, updated_at, version | Unique slug; FK airport; approved assets only |
| routes | id, origin_airport_id, destination_airport_id, display_order, publish_status, created_at, updated_at, version | Unique directed airport pair; distinct endpoints; curated discovery, not live inventory |
| offers | id, route_id nullable, title VARCHAR(160), description TEXT, conditions TEXT, starts_at nullable, ends_at nullable, publish_status, display_order, created_at, updated_at, version | Optional FK route; start before end when both supplied; no fare/price fields |
| testimonials | id, display_name VARCHAR(120), review TEXT, consent_recorded_at nullable, publish_status, display_order, created_at, updated_at, version | Publish only with verified permission and approved review; no invented reviews |
| content_sections | id, page_key VARCHAR(40), section_key VARCHAR(80), draft_payload JSON nullable, published_payload JSON nullable, published_at nullable, updated_by nullable, created_at, updated_at, version | Unique page_key + section_key; typed per-section schema, public allowlist reads only published payload; no raw executable HTML |
| agency_settings | setting_key VARCHAR(80) PK, value_json JSON, updated_by nullable, updated_at, version | Allowlisted non-secret values; public projection only approved contact/social fields; secrets outside DB |
| inquiry_idempotency | key_hash BINARY(32) PK, payload_hmac BINARY(32), inquiry_id, created_at, expires_at | FK inquiry; unique high entropy client key; keyed canonical payload digest; bounded retention, conflicting reuse rejected |
| notification_outbox | id, inquiry_id, event_kind, state, attempts, next_attempt_at, lease_until nullable, lease_token nullable, sent_at nullable, last_error_code nullable, created_at, updated_at | Unique inquiry_id + event_kind for initial notification; minimal payload derived at send time; no raw SMTP errors or secret/PII logs |
| audit_events | id, actor_admin_id nullable, actor_kind, action, entity_kind, entity_id nullable, occurred_at, metadata JSON nullable | Append-only operational access; allowlisted metadata only, no contact fields, request bodies, credentials or private quote data |

Optional extensions requiring confirmation: inquiry_notes and booking_notes (parent FK, author, text, timestamps; private); staff assignment/roles, manual intake, approved CSV exports and media management. No tables for fares, revenue, payments, passports, airline credentials, PNR or ticket issuance in baseline. FAQ entries may use typed content section payload; split into separate FAQ table only if editorial requirements justify it.

## Relationships
```mermaid
erDiagram
 CUSTOMERS ||--o{ INQUIRIES : submits
 AIRPORTS ||--o{ INQUIRIES : origin
 AIRPORTS ||--o{ INQUIRIES : destination
 INQUIRIES ||--|{ INQUIRY_STATUS_HISTORY : records
 INQUIRIES ||--o{ INQUIRY_CONTACT_EVENTS : receives
 INQUIRIES ||--o| BOOKINGS : may_become
 BOOKINGS ||--|{ BOOKING_STATUS_HISTORY : records
 INQUIRIES ||--o{ NOTIFICATION_OUTBOX : queues
 INQUIRIES ||--o{ INQUIRY_IDEMPOTENCY : deduplicates
 AIRPORTS ||--o{ DESTINATIONS : describes
 AIRPORTS ||--o{ ROUTES : origin
 AIRPORTS ||--o{ ROUTES : destination
 ROUTES o|--o{ OFFERS : promotes
 ADMINS ||--o{ ADMIN_SESSIONS : owns
 ADMINS o|--o{ AUDIT_EVENTS : performs
```
All operational FKs default RESTRICT; no cascading customer/inquiry deletion. Session expiry/revocation and retention cleanup are explicit controlled operations. Deactivate staff/airports rather than destroying history. Customer anonymization and related records/backups require approved retention process; preserve nonidentifying aggregate integrity where lawful.

## Lifecycle and transaction rules
Inquiry status allowlist New, Contacted, Quoted, Confirmed, Cancelled (store stable codes new/contacted/quoted/confirmed/cancelled). Source website, whatsapp, phone, email, unknown/other; website server assigns source, manual channels only if approved. Trip one_way/round_trip; inquiry individual/group; class allowlist and passenger maximum pending. Dates checked against agency local date on new submission, not on historical records. Return date >= departure when round trip; null for one-way. Validate airport code and normalize route direction.
1. Validate public submission and idempotency key. Within one transaction create/link customer under approved identity policy (default no automatic merge, create separate record if uncertain), inquiry, initial New history, outbox row and idempotency mapping. Lock/unique key resolves concurrent retries; rollback losing transaction, retrieve committed mapping; return same reference only for matching digest. Never expose customer record or inquiry lookup publicly. If key expired, retry behavior must be explained and tested.
2. Status update: authorize actor, lock inquiry or compare expected version, validate allowed transition, update current status and append history/audit atomically. Initial normal flow New -> Contacted -> Quoted -> Confirmed; cancellation and reopening rules pending. Record genuine first contact event transactionally with Contacted transition when appropriate; contact click alone does not change status. Repeated same-status requests are no-op or conflict, not duplicate events.
3. Booking: authorized agency verifies confirmation, lock linked inquiry, require approved eligible state, copy agreed itinerary fields, insert booking and initial history/audit in transaction; unique inquiry link protects concurrent duplicate creation under proposed one-to-one rule. Inquiry confirmation is not ticket issuance. Booking states proposed pending/confirmed/cancelled/completed, not approved; final transitions and interaction with inquiry cancellation to be agreed.
4. Publish: validate content and permissions, commit published snapshot and audit together. Public queries filter published status, valid time windows and active public routes; publish workflow must account for Astro rendering/cache/rebuild policy. No private data in published payload.
5. Mail: durable outbox created in same transaction as inquiry. Verified cron/worker claims eligible row with bounded lease and fencing token, sends via approved SMTP, records success or retry with backoff and capped attempts; expired claims recover. SMTP cannot guarantee exactly-once delivery across crash after send; use stable message identifier where possible and disclose possible duplicate notifications. Inquiry remains stored even if delivery fails.

## Index plan
inquiries: UNIQUE reference; (created_at,id), (status,created_at,id), (source,created_at,id), (customer_id,created_at,id), (origin_airport_id,destination_airport_id,created_at).
history: (inquiry_id,occurred_at,id), (new_status,inquiry_id); contact events (inquiry_id,occurred_at,id).
bookings: UNIQUE reference and proposed UNIQUE inquiry_id; (status,departure_date,id), (created_at,id). booking history (booking_id,occurred_at,id).
outbox: (state,next_attempt_at,id), (state,lease_until); sessions/idempotency (expires_at); audit (occurred_at,id), (entity_kind,entity_id,occurred_at).
Public content: (publish_status,display_order,id), offers validity indexes as justified. Avoid redundant indexes; confirm with EXPLAIN and representative synthetic workloads. Pagination deterministic using date + ID. Search parameterized, bounded, authorized; no PII in logs or URLs.

## Dashboard analytics mapping
Use ADMIN-WIREFRAMES.md definitions. Query a consistent snapshot at refresh time; convert selected agency date range to half-open UTC bounds. Status cards/donut: inquiry creation cohort grouped by current status; counts reconcile. Trend: group by local date/week/month, fill known empty days. Conversion: distinct cohort inquiry IDs ever reaching stage in history, count once; denominator all cohort, zero -> unavailable; if skips permitted use stage bars. Response time: first genuine contact minus created_at, median among contacted, exclude uncontacted and show counts. Customers: distinct customer record IDs created in range (not guaranteed unique persons until identity policy approved). Booking activity: booking creation cohort; upcoming departures separately filter confirmed booking status and DATE >= current agency date. Routes: normalized directed airport pair, top five + other. Sources: stored intake channel only. Recent activity: authorized audit/history summaries. No fabricated metrics, public analytics, revenue or fare values. Aggregate on demand initially; cache/materialize only after profiling, with access control and freshness label.

## Privacy, integrity and recovery
Restrict DB user to necessary operations; migration account separate; no public database credentials. Server-side authorization, secure sessions, password hashing policy Task 11. Encrypt transport where supported and backups, restrict private exports, avoid storing PII in telemetry; redact audit metadata. Set retention for sessions, idempotency, outbox, PII and backups with client. Versioned additive migrations after approval; record checksums, backup before change, restore into isolated DB and verify counts/FKs/history/outbox before switching. Never run destructive migrations automatically. Use synthetic records only for tests.

## Verification plan and open decisions
After approval: verify MariaDB version/constraints, FK restrictions, date/class validation, duplicate submission races, conflicting idempotency reuse, concurrent transitions and booking creation, rollback on history/outbox failure, worker lease expiry and SMTP failure, publication isolation, analytics on known synthetic cohorts (zero counts, repeated stages, cancellations, timezone boundary, first contact median), authorization and backup restore. No DB or migrations exist and no SQL/runtime tests performed.
Open: identity matching and contact requirements, class/passenger limits, one booking per inquiry, booking and cancellation/reopening policy, staff roles, notes and manual entry, quote storage, airport dataset license, retention, hosting and exact MariaDB version. Task 10 API specification will use these proposed entities and document unresolved contracts. No implementation, purchase or deployment authorized.
