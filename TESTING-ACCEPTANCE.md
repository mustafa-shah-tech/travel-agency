# Testing and acceptance criteria — Task 14
2026-12-15 | Proposed verification plan only | No application, tests or deployment executed.
Sources: PRD.md AC01–AC10, PUBLIC-WIREFRAMES.md, ADMIN-WIREFRAMES.md, DATABASE-SCHEMA.md, API-SPECIFICATION.md, SECURITY-PLAN.md, HOSTING-RESEARCH.md, SEO-STRATEGY.md. Task 11 mandatory security requirements take precedence over earlier preliminary authentication contracts; reconcile MFA and role schema/API before implementation.

## Test strategy
After explicit Task 20 approval: unit tests (Vitest), integration tests against isolated MariaDB matching target version, OpenAPI contract tests, browser E2E (Playwright Chromium/Firefox/WebKit), real Android/iOS device checks, visual regression, axe plus manual accessibility, Lighthouse mobile lab, bounded authorized load tests, static/dependency/secret scans and authorized staging dynamic tests. Tools are candidates until reviewed and pinned. Never use real customer data, production secrets or destructive tests against live systems. Synthetic fixtures with deterministic clock, known IDs, mocked mail and isolated database; reset between tests. Keep sensitive test logs and scan artifacts private. Each row below is a planned scenario group; expand into individual executable cases with positive, negative and boundary variants. P0 = mandatory release blocker; P1 = important, fix or explicitly accept residual risk if non-mandatory. All mandatory security controls P0 regardless of scanner severity.

## Public functionality
| ID | Priority | Scenario | Pass condition / trace |
|---|---|---|---|
| PUB01 | P0 | Nine public URLs, desktop/mobile navigation, direct deep links, back/forward | All approved pages return 200, correct active links and no broken paths; AC01 |
| PUB02 | P0 | Quote form individual/group, one-way/round-trip, prefilled route | Correct values and conditional return field, no stale return date, usable review; AC02/03 |
| PUB03 | P0 | Missing fields, invalid dates, identical/inactive airports, invalid class/count/contact, boundary lengths | Server rejects invalid values with safe field errors; no rows or emails on rejection; AC02/03 |
| PUB04 | P0 | Submit success, network disconnect, timeout, double click and retry | Reference only after commit; same key/payload gives same receipt; conflicting key 409; preserved form on recoverable failure; no reservation claim |
| PUB05 | P0 | Route cards, offer validity, testimonials, unpublished data | Only approved live content visible; no fares, fake urgency or private fields |
| PUB06 | P0 | Contact, WhatsApp, telephone, email, map and social | Approved destinations, accessible links, external click not counted as inquiry; AC07 |
| PUB07 | P1 | Loading, empty, unavailable service, custom 404 | Actionable states, actual 404, no stack traces, no fake results |

## Admin workflows and analytics
| ID | Priority | Scenario | Pass condition |
|---|---|---|---|
| ADM01 | P0 | Login, MFA, logout, expiration and recovery | No access until full MFA; safe session handling per SEC cases |
| ADM02 | P0 | Inquiry search/filter/sort/pagination/detail | Correct authorized records; deterministic ordering; no PII in URL; empty/errors handled |
| ADM03 | P0 | Status transition and contact history | Allowed flow only; genuine contact counted; actor/time/history atomic; version conflict safe |
| ADM04 | P0 | Customer records/history/edit | Correct links; no unintended merges; stale edits rejected; access controls |
| ADM05 | P0 | Booking creation/status/itinerary | Eligible inquiry only; no duplicate booking under approved cardinality; status distinct from ticket issuance |
| ADM06 | P0 | CMS drafts, publish/unpublish, expired offer | Permission checks; draft isolation; approved live content reflects verified deployment/cache state |
| ADM07 | P0 | Settings, staff permissions, security actions | Only allowlisted fields, recent MFA where required, no secret exposure |
| ADM08 | P1 | Dashboard charts and drilldown | Consistent snapshot and metric definition; empty vs unavailable explicit; aggregate permission scope |
| ADM09 | P1 | Optional notes, reports, exports, manual entry, media | Test only if approved; otherwise absent/disabled on UI and API |
| ADM10 | P1 | Responsive navigation, tables, confirmations, unsaved edits | Accessible mobile cards/detail, no horizontal page overflow, no silent loss |
Trace ADM02–07 to AC04/05/06; ADM08 to ADMIN-WIREFRAMES.md analytics contract.
Analytics fixture example (synthetic): 5 inquiries in one cohort with current statuses new/contacted/quoted/confirmed/cancelled each count 1. Cancelled previously reached confirmed, confirmed reached stages normally; confirmed-ever count 2, conversion 40%, not current confirmed 20%. First genuine contact delays 10,20,40,50 minutes among four contacted -> median 30 minutes, pending 1. Repeated history events do not inflate funnel. Test no cohort (rate null), no contacts (median null), equal timestamp tie-break, local midnight UTC conversion, incomplete data, directed routes, top five + other, source unknown and click not inquiry. Separate booking-created date from departure date. Customer count is records, not guaranteed unique persons until matching approved.

## API, database, notification and recovery
| ID | Priority | Scenario | Pass condition |
|---|---|---|---|
| API01 | P0 | Contract on every enabled method/path | Expected schema/status, strict content type, unknown fields rejected, safe DTO, no secret/raw rows |
| API02 | P0 | Missing/expired session, wrong role/object, CSRF | Correct 401/403/404 policy, no side effects, no leakage |
| API03 | P0 | Oversize/malformed body, pagination/date limits, ambiguous params | Bounded processing and correct safe 4xx/429; no crash |
| DB01 | P0 | FK, unique/check constraints, dates, enum and migration | Invalid state rejected at appropriate layer, actual DB version verified |
| DB02 | P0 | Concurrent identical/conflicting inquiry submissions | One committed logical inquiry and initial history/outbox; replay safe |
| DB03 | P0 | Concurrent status updates and booking creates | One valid winner; stale/conflict response; no duplicate history/booking |
| DB04 | P0 | Inject controlled transaction failure before history/outbox/audit commit | Whole mutation rolls back, no partial success |
| DB05 | P0 | Least privilege and retention | Runtime cannot mutate append-only audit or run migrations; explicit approved retention |
| MAIL01 | P0 | SMTP success/failure/timeout and retry | Inquiry durable before send; observable failure, bounded retry |
| MAIL02 | P0 | Worker crash/lease expiry and competing worker | Safe lease recovery; possible SMTP duplicate documented, never lost inquiry |
| REC01 | P0 | Daily backup, encryption, independent access and restore | Restore isolated DB/files, verify checksums/counts/FKs/history/outbox, measured RPO/RTO meet approved targets |
| REC02 | P0 | Failed release and rollback | Prior verified artifact restores service, data migration compatibility checked, no destructive rollback |
Trace API/DB/MAIL to AC02–06/08, REC to AC10. Test with synthetic records, actual provider constraints and mock SMTP before authorized staging delivery.

## Security verification matrix
| ID | Scope | Pass condition |
|---|---|---|
| SEC01 | Authentication/passwords | Generic errors, breached-password rejection, approved Argon2id parameters, no plaintext, account/IP throttling |
| SEC02 | MFA enrollment/challenge/recovery | Pending challenge cannot access API; expired/reused challenges rejected; TOTP replay prevention, one-time recovery and strong reset audit |
| SEC03 | Session | Secure HttpOnly host-only cookie, rotation, idle/absolute expiry, revocation on reset/disable/permission change, no fixation or token leakage |
| SEC04 | Authorization | Deny by default; test every endpoint/action/object across anonymous, pending MFA, allowed/disallowed role; list, search, analytics and exports included |
| SEC05 | CSRF and origin | Reject missing/invalid token and disallowed origin for writes; login origin protection, no state-changing GET or unsafe CORS |
| SEC06 | Injection | Controlled synthetic SQL, command, template, header/email injection classes treated as data or rejected; no execution, disclosure or mutation |
| SEC07 | XSS/CMS | Stored/reflected/DOM unsafe content rendered inert, safe JSON-LD, URL schemes restricted, enforced CSP and no executable embeds |
| SEC08 | Request validation | Reject malformed UTF-8/JSON, duplicate parameters, oversized/nested values, unsafe object keys, mass assignment, ReDoS cases; bounded CPU/memory |
| SEC09 | SSRF/traversal/redirect | No arbitrary fetch/path/shell; allowlists and safe redirect handling; if fetch enabled block private targets and redirects |
| SEC10 | Edge and HTTP | Verify TLS/HSTS policy, WAF rules, trusted proxy/Host, origin bypass blocked, malformed HTTP framing rejected, rate limits and request budgets |
| SEC11 | Browser/cache | CSP, frame denial, nosniff, referrer/permissions policy; private no-store, no CDN/service worker leakage, no tokens/PII in persistent storage |
| SEC12 | Upload/malware | If enabled test invalid format/signature, size/dimension/bomb limits, safe names, quarantine, approved benign antivirus test artifact, scanner failure closed and raster re-encode; otherwise all upload routes disabled |
| SEC13 | Supply chain | Reviewed lockfile, dependency and secret scan, SAST, SBOM, pinned Actions and restricted CI permissions, verified artifact |
| SEC14 | Data and privacy | Public DTOs omit contacts/private fields, no credentials in source/logs, restricted DB/backup access, audit metadata redacted, export formula safety if approved |
| SEC15 | Operational security | Alerts on auth/WAF/errors/backup/outbox; incident drill revokes sessions, isolates service and restores clean state; SPF/DKIM/DMARC verified |
| SEC16 | Authorized DAST/manual review | OWASP ZAP candidate against isolated staging; manual business logic and access review; triage findings and retest fixes |
All SEC cases P0. Map each applicable OWASP ASVS 5.0.0 L2 requirement and selected L3 requirements by exact ID to test/evidence during implementation; this matrix is not a completed ASVS audit. No active scanning outside authorized scope. No unresolved exploitable critical/high findings, no missing mandatory controls, no claim of total immunity. Independent penetration test recommended subject to budget; if required by agreed scope, must pass before release.

## UI, accessibility, performance and SEO
| ID | Priority | Scenario | Pass condition |
|---|---|---|---|
| UX01 | P0 | 320/360/390/768/1024/1440+ widths, portrait/landscape | No clipped critical content; usable form/calendar/table/drawer and safe areas |
| UX02 | P0 | Keyboard and screen reader | Logical focus, visible indicator, labels, error announcements, dialog focus return, skip links |
| UX03 | P0 | WCAG 2.2 AA applicable checks | Manual contrast, zoom/reflow, target size, reduced motion and semantic checks; automated axe findings triaged |
| UX04 | P1 | Visual regression | Approved premium design consistent, no unexpected layout shifts, hover/touch fallbacks |
| PERF01 | P1 | Lighthouse mobile cold runs (3, median) | Proposed performance >=90, SEO/accessibility >=95; retain run config and screenshots |
| PERF02 | P1 | Core Web Vitals | Proposed p75 LCP <=2.5s, INP <=200ms, CLS <=0.1 with sufficient field data; unavailable reported honestly |
| PERF03 | P0 | Bounded authorized load and slow network | Proposed initial staging 20 concurrent visitors, 5 staff; p95 inquiry API <=1s excluding network, read <=500ms, <1% unexpected errors, no data loss; calibrate with host/client before execution |
| SEO01 | P0 | All nine public pages | Crawlable HTML, unique title/meta/H1, canonical, correct 200/404/redirect and internal links |
| SEO02 | P0 | Sitemap/robots/private isolation | Only canonical published pages listed; no private data; staging protected, production not accidentally noindex |
| SEO03 | P1 | Schema and social cards | Valid truthful structured data, page-specific Open Graph/X previews, no fares or fake reviews |
| SEO04 | P1 | Post-launch Search Console/Bing | Client ownership and sitemap submission/receipt; monitor actual indexing, not guarantee ranking |
Trace UX/PERF/SEO to AC01/09. Performance thresholds are proposed planning targets, not actual scores or provider SLA. Accessibility is not established by Lighthouse alone.

## Test evidence and CI gates
Each case record: ID and requirement reference, environment/version, commit SHA, date/tester, fixture/preconditions, expected and actual, status NOT RUN/PASS/FAIL/BLOCKED/N/A, sanitized evidence link, defect and retest link. N/A requires rationale and owner approval. Unit/integration/contract/typecheck/lint/build/security checks on PRs; browser smoke on staging release candidate; full regression before release and after material changes. Proposed coverage target >=80% lines/branches for core validation/auth/business logic, plus explicit critical-path and negative-case coverage; numeric coverage not substitute for correctness. Reproducible npm ci, pinned tools, no secrets in untrusted workflows. Flaky tests investigated, not silently skipped. Record exact build artifact hash and deployment commit. No real customer information in public repository.

## Acceptance gates and client UAT
G0: Task 20 explicit approval, final scope/roles/policies, provider and security feasibility, amended MFA/API/schema. G1: local/CI build and core tests pass. G2: isolated staging full functional, security, accessibility and recovery verification; all P0 pass, no known exploitable critical/high, mandatory controls cannot be waived. G3: client UAT using synthetic scenario: submit round trip, receive reference, staff MFA login, contact/quote/confirm, create booking, inspect analytics, edit/publish approved content, verify mobile and notification, demonstrate restore and account recovery. Record client sign-off privately with issues and approved P1 exceptions. G4: authorized production deployment and non-destructive smoke, TLS, monitoring, backup freshness, real approved links and public content; rollback on failure. G5: training, ownership/credential transfer through secure channel, maintenance and support ownership. Search console and field performance may require post-launch evidence; track as pending not failed if no data. No release without client acceptance and required evidence. Task 15 expands implementation checklist.
All tests NOT RUN: no app, environment, provider purchase or implementation authorized. Open decisions: final traffic/load targets, booking/identity policies, staff roles, optional features, retention, RPO/RTO and client UAT participants.
