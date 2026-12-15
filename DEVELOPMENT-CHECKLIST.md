# Development master checklist — Task 15
2026-12-15 | All implementation items NOT STARTED / BLOCKED by Task 20.
Read AGENTS.md, CONSTRAINTS.md, ARCHITECTURE.md, ROADMAP.md, CHECKLIST.md, TESTING-ACCEPTANCE.md and FINAL-PREDEVELOPMENT-REVIEW.md before beginning. Follow one scoped item per change; do not silently expand scope. Record commit, test evidence, defects, rollback and next item in DIFFS.md, BUGS.md and HANDOVER.md. Do not count preparation as implementation.

## Phase A — approval and architecture (ROADMAP 00–01)
- [ ] D01 Obtain explicit client authorization, agreed scope, commercial terms, schedule, ownership and private approval evidence; Task 20.
- [ ] D02 Confirm branding, approved copy/assets, routes, contacts, privacy and content rights; client questionnaire.
- [ ] D03 Resolve inquiry identity matching, contact fields, limits, status transitions, booking cardinality/lifecycle and retention.
- [ ] D04 Confirm staff permission matrix, MFA/recovery and security ownership; amend database and API contracts, including challenge/session/recovery records.
- [ ] D05 Confirm CMS draft/publication model and contact-event deduplication; decide optional scope explicitly.
- [ ] D06 Obtain provider compatibility confirmation, approved costs/renewals, secure origin isolation, mail, restore and staging feasibility.
- [ ] D07 Test authorized target environment: Node 24, MariaDB, Astro SSR, native hashing dependency and worker scheduling; record architecture decision.

## Phase B — tooling (ROADMAP 02)
- [ ] D08 Initialize npm workspaces, Astro/React public, React/Vite admin, Express and shared TypeScript schemas.
- [ ] D09 Pin dependency versions/lockfile, verify licenses, build scripts and supported runtime.
- [ ] D10 Configure lint/typecheck/format, environment schema and secret exclusion.
- [ ] D11 Set up isolated synthetic DB/test fixtures and mock mail.
- [ ] D12 Configure least-privilege CI, unit/integration/build checks, secret/dependency/SAST scans, pinned actions.
- [ ] D13 Establish evidence/defect tracking and release artifact hashing; keep private artifacts outside public repository.

## Phase C — public website (ROADMAP 03–04)
- [ ] D14 Approve rendered mobile/desktop design, brand tokens and typography.
- [ ] D15 Implement accessible components, responsive grid, navigation/drawer and footer.
- [ ] D16 Build Home and cinematic aviation hero.
- [ ] D17 Build About and verified credibility sections.
- [ ] D18 Build Flight Tickets and shared two-stage inquiry interface.
- [ ] D19 Build Domestic Flights and curated route cards.
- [ ] D20 Build International Flights and curated route cards.
- [ ] D21 Build Offers without public prices, validity and conditions.
- [ ] D22 Build Group Bookings with group variant of inquiry.
- [ ] D23 Build Contact with approved channels and map.
- [ ] D24 Build FAQs, approved privacy notice and true 404.
- [ ] D25 Build route prefill, accessible autocomplete, trip dates, passengers/class, review and error states.
- [ ] D26 Implement restrained cinematic motion, CSS depth and reduced-motion/touch fallbacks; optional libraries only after review.
- [ ] D27 Optimize licensed images/fonts, page metadata, canonical, sitemap, robots, JSON-LD and social cards.
- [ ] D28 Review UI/UX Pro Max, Unslop and Humanizer references, pin reviewed revisions if authorized, record actual evidence; visual and accessibility review.

## Phase D — database and API (ROADMAP 05–06)
- [ ] D29 Finalize schema and versioned migrations; foreign keys, constraints, indexes, private DB accounts.
- [ ] D30 Add approved MFA/role/challenge/recovery and deduplication/publication extensions.
- [ ] D31 Generate synthetic seed data and test rollback/restore; no production data.
- [ ] D32 Write machine-readable OpenAPI and strict request/response schemas.
- [ ] D33 Mount public routes and published DTO projections; verify same-origin routing.
- [ ] D34 Implement atomic inquiry + initial history + outbox + idempotency.
- [ ] D35 Handle replay, conflicting keys, validation errors, concurrency and safe request IDs.
- [ ] D36 Implement notification worker with lease/retry and approved SMTP; durable inquiry unaffected by mail failure.

## Phase E — secure admin (ROADMAP 07–10)
- [ ] D37 Implement invited accounts, secure password hashing, breached-password check and progressive throttling.
- [ ] D38 Implement mandatory MFA, passkey preferred/TOTP fallback, recovery codes and controlled recovery.
- [ ] D39 Implement hashed server sessions, CSRF, expiry, rotation, revocation and reauthentication.
- [ ] D40 Implement deny-by-default permissions and object-level checks for every endpoint.
- [ ] D41 Build premium classic shell, responsive sidebar/topbar, login and session-expired views.
- [ ] D42 Build dashboard KPI cards, trend/status/conversion/source/route/booking charts, upcoming departures and activity.
- [ ] D43 Verify analytics mathematics against synthetic cohorts; no fake metrics or unauthorized drilldowns.
- [ ] D44 Build inquiry list/search/filters/pagination and protected details.
- [ ] D45 Build contact events, transition workflow, history and concurrent-write safeguards.
- [ ] D46 Build customer list/detail/history and approved edits.
- [ ] D47 Build booking creation, itinerary, status/history and duplicate prevention.
- [ ] D48 Build destination/route management.
- [ ] D49 Build offer management, expiration and publication controls.
- [ ] D50 Build testimonial management and consent verification.
- [ ] D51 Build content sections, drafts, preview/publish/unpublish and settings.
- [ ] D52 Implement optional features only if explicitly approved; otherwise verify absent/disabled.
- [ ] D53 Integrate safe media handling only if approved and scanner/quarantine verified; otherwise no upload endpoint.

## Phase F — security, integrations and QA (ROADMAP 11–12)
- [ ] D54 Validate contact/social/maps and email sender authenticity.
- [ ] D55 Configure HTTPS, origin restrictions, WAF/rate limits, trusted proxies, secure headers and CSP.
- [ ] D56 Enforce bounded inputs, prepared SQL, safe rendering, restricted egress and no private caching.
- [ ] D57 Configure audit, alerts, secret rotation and incident response.
- [ ] D58 Trace applicable ASVS L2/selected L3 controls and run SEC01–SEC16.
- [ ] D59 Execute public/admin/API/database/mail regression and contract tests.
- [ ] D60 Execute mobile/browser/accessibility/visual checks.
- [ ] D61 Execute authorized staging load and SEO checks; document performance results.
- [ ] D62 Review dependency/secret/SAST/SBOM and authorized DAST; remediate and retest.
- [ ] D63 Verify backups, isolated restoration, migration rollback and incident drill.
- [ ] D64 Obtain client UAT sign-off; all P0 pass, no unresolved exploitable high/critical findings.

## Phase G — release and ownership (ROADMAP 13–14)
- [ ] D65 Prepare client-owned production accounts, DNS, certificates, secure secrets and verified build artifact.
- [ ] D66 Execute approved migration/release with backup and rollback checkpoints.
- [ ] D67 Run non-destructive production smoke, origin/TLS/cache/monitoring and backup freshness checks.
- [ ] D68 Verify approved public content and contact links; submit sitemap to client-owned search properties.
- [ ] D69 Deliver source access, training, recovery guide, export, secure credential transfer and renewal register.
- [ ] D70 Confirm maintenance ownership, final acceptance and outstanding post-launch monitoring.
## Definition of done
For each item record dependency completion, scoped diff, commit SHA, actual test results, unresolved risks, owner and rollback. No phase may bypass SECURITY-PLAN.md or TESTING-ACCEPTANCE.md. G0–G5 release gates remain binding; G0 approval is not production authorization. All 70 implementation items remain unchecked. Next implementation item D01 only after genuine client response; preparation Task 16 is deployment/handover plan.
