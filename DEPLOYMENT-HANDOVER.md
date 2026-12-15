# Deployment and handover plan — Task 16
2026-12-15 | Proposed runbook; no deployment authorized or performed.
## Ownership and prerequisites
Client owns domain registrar, hosting, DNS/Cloudflare, mail, backup and search properties; developer receives delegated least-privilege access. Record account owner, recovery contact, renewal dates, service costs and support responsibilities privately. MFA on privileged accounts. No credentials, client identity or commercial terms in public repo. Confirm Task 20 approval, D01–D07, provider compatibility and approved scope before procurement. Production release requires G1–G3 and separate authorization.
## Environments and release
Local synthetic data; isolated authenticated staging with separate DB, secrets, SMTP sandbox and noindex; production private DB and approved content only. Pin Node 24 patched runtime and tested MariaDB version. Build once from reviewed commit using npm ci, lint/typecheck/test/build, scan and hash artifacts. Publish only compiled public assets/admin bundle and required server runtime; configuration outside document root. Use provider-supported process supervisor/Passenger or VPS service, non-root privileges, private DB user, separate migration account. Verify Astro SSR/publication behavior and /api, /admin routing.
## Deployment sequence
1. Confirm approved change window, release artifact SHA, migration compatibility, UAT, security evidence and owner authorization.
2. Verify encrypted independent backup and isolated restore; snapshot current release/config and record current schema version. Never overwrite sole backup.
3. Provision private DB, least-privilege accounts and injected secrets; set TLS, proxy trust, exact host/origin rules, WAF, cache bypass for private paths. Use Cloudflare full strict with verified origin isolation or approved tunnel; verify no direct bypass.
4. Apply reviewed versioned migrations with migration account, check constraints and counts; avoid destructive migrations. Stop on unexpected result. Deploy verified artifact to versioned release location, switch atomically where supported, restart and check readiness. Worker uses durable outbox and safe leases.
5. Configure approved domain/DNS, HTTPS certificate renewal, SPF/DKIM/DMARC and verified SMTP; no secrets in logs. Confirm public metadata, approved links and sitemap; staging remains protected.
6. Non-destructive smoke: nine public pages, valid synthetic inquiry only with explicit production test approval (otherwise staging), authenticated MFA/session, authorized dashboard, API health, content, mail queue, TLS/headers, origin restrictions, monitoring and backup freshness. Remove approved synthetic test records through controlled policy only.
7. Obtain client confirmation, monitor error/latency/auth/queue metrics, record release evidence. Submit sitemap in client-owned search properties after public launch.
## Rollback and incidents
Stop rollout on failed migration, incorrect permissions, private leakage, critical/high exploitable issue, repeated errors or failed smoke. Restore prior verified artifact/config if schema compatible; otherwise use reviewed forward fix or restore isolated backup and controlled cutover after data-loss assessment and authorization. Never blindly downgrade schema or overwrite live DB. Preserve restricted evidence, revoke compromised sessions, rotate secrets, isolate affected components, notify authorized owner, validate clean recovery. Proposed RPO 24h and RTO 4h subject to approved provider/contract and measured restore; daily independent encrypted backup, retention and periodic restore agreed privately.
## Handover package
- Source/release access, dependency/license inventory, architecture/API/schema and test evidence.
- Admin manual and training: MFA/recovery, inquiry/contact/quote/confirm, booking records, content publishing, reports if approved.
- Hosting/domain/DNS/mail/backup ownership and renewal register; secure credential transfer via approved password manager; revoke temporary developer access, rotate bootstrap credentials.
- Deployment, rollback, restore and incident runbooks; encrypted database export only to authorized recipient.
- Support scope, response expectations, maintenance/patch schedule, renewal responsibilities and known limitations; no implied unlimited maintenance or ranking guarantee.
- Client UAT and final acceptance recorded privately; public repo stores sanitized status only.
## Ongoing operations
Monitor uptime, auth anomalies, queue failures, backup age, certificate expiry and resource use; review patches and access regularly, restore drill at agreed cadence, verify public search health monthly. Owner and cost commitments pending. All deployment steps NOT RUN. See TESTING-ACCEPTANCE.md G0–G5 and SECURITY-PLAN.md.
