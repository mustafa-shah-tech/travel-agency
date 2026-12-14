# Technology stack — Task 05
Date: 2026-12-14 | Proposed planning baseline; no client implementation approval.

## Decision
Astro public site with selectively hydrated React components, React admin interface, TypeScript, Tailwind CSS, Express API on Node.js 24 LTS, MariaDB. Prefer a modular monolith and same-origin deployment. Astro static output for stable pages; Express serves compiled assets and handles dynamic public content. For editable SEO-critical pages, prefer Astro on-demand rendering via Node middleware integrated with Express, subject to hosting compatibility; fallback static build with an explicitly tested publish/rebuild process, not silent stale content. Validate deployment in Task 12 and after approval before finalizing. No separate cloud database required in baseline.

## Components
| Layer | Candidate | Rationale |
|---|---|---|
| Public frontend | Astro + React islands | Crawlable HTML, selective hydration, low JS |
| Admin | React + Vite | Interactive forms/tables, separate bundle under /admin |
| Language/style | TypeScript, Tailwind, CSS tokens | Shared types and design consistency |
| Motion | CSS transforms, GSAP/ScrollTrigger, progressive native View Transitions | Cinematic reveals and lightweight 3D; cleanup on navigation |
| Conditional motion | Lenis; Three.js only if separately approved | Native scroll default; no heavy WebGL baseline |
| Icons | Lucide | Consistent SVG icons |
| API | Express on Node.js 24 LTS | Hosting advertises support; stable runtime |
| Database | MariaDB via mysql2 or compatible driver | Relational transactions, foreign keys, parameterized queries |
| Validation | Zod | Shared schemas; server authoritative |
| Authentication | Server-side sessions in database, vetted password hashing, secure cookies | No tokens in localStorage; CSRF, session rotation, role checks |
| Mail | Nodemailer + approved SMTP | Transactional outbox/retry; no lost inquiries |
| Testing | Vitest, Playwright, accessibility tooling | Unit, integration and browser tests |
| Quality | ESLint, Prettier, TypeScript checks, GitHub Actions | Reproducible builds and review |
| Package manager | npm workspaces, lockfile | One repo, reproducible installation |

## Alternatives
React SPA alone: simpler frontend but extra work for crawlable metadata/content. Next.js: viable SSR and advertised host support but not needed for this inquiry-focused project. Astro-only backend: fewer moving parts but Express preserves explicit API boundary and flexibility. Firebase/Supabase: possible alternatives, additional provider/account and cost complexity; no need now. WordPress: mature content editing, but custom inquiry workflow and premium motion favor proposed stack. No Docker, Redis, PostgreSQL, paid flight API or online payments in shared-hosting baseline.

## Proposed logical structure (documentation only)
apps/web (Astro public), apps/admin (React), apps/server (Express), packages/shared (schemas/types), packages/design (tokens), database/migrations, tests, docs. No directories or code created by this task. Build admin and public bundles separately; mount /api and /admin with correct route precedence, authenticated API and noindex admin. Do not expose server files, configuration or database credentials in public root. Public content allowlist and private quotes never returned by public API. Uploads, if approved, require MIME/size checks, safe names and restricted storage. Same-origin HTTPS, least-privilege database user, rate limits, transactional inquiry + outbox, recoverable retries using a verified scheduled worker/cron; no dependence on persistent background process without provider validation.

## Hosting evidence and open gates
HosterPK advertises Node.js 24, Express, MariaDB, Git/npm and static assets on shared plans, with Plan III as candidate. Node 24 is still LTS. This is documentation evidence, not a live deployment test. Confirm exact Node patch, cPanel startup/Passenger integration, Astro middleware support, reverse routing, environment variables, database version/limits, TLS, SMTP quotas, cron availability, backups/restore, storage and resource limits, image handling, SSH, logs, staging and rollback. If unsupported, reconsider architecture/provider before purchase; never silently downgrade to an EOL runtime. Exact dependency versions pinned only after approval and compatibility/security/license checks. No price guarantee.

## Sources
- https://www.hosterpk.com/nodejs-hosting
- https://nodejs.org/en/about/previous-releases
- https://docs.astro.build/en/concepts/islands/
- https://docs.astro.build/en/guides/view-transitions/
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/

## Verification plan
After authorization: install pinned dependencies, audit licenses/security, typecheck, lint, unit/integration tests, build both frontends, smoke test same-origin routes, confirm content publish behavior, session and CSRF controls, database migrations, notification retry, accessibility, reduced motion and performance on mobile. Record evidence, no invented results. Task 05 selects the proposed stack only; Task 12 verifies hosting in detail. Next Task 06 sitemap/navigation.
