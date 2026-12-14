# Verification checklist

## Approval gate
- [ ] Client approves scope, commercial terms, ownership and schedule.
- [ ] Hosting runtime, database, SSL, email and backup capabilities verified.
- [ ] Approval recorded in DECISIONS.md and HANDOVER.md.

## Before delivery (not started)
- [ ] All nine pages and mobile/tablet layouts tested.
- [ ] Form validation, date rules, passenger counts and duplicate submissions tested.
- [ ] Inquiry saved before notification; failed email recoverable.
- [ ] Admin authentication, authorization, status history and content CRUD tested.
- [ ] No public prices or private customer data exposed.
- [ ] SEO metadata, sitemap, accessibility and performance checked.
- [ ] Dependency audit, secret scan, automated tests and production build pass.
- [ ] Backup restore, rollback, TLS, deployment smoke tests and client acceptance verified.

Record evidence and commit SHA for each check; do not mark complete without evidence.

## Mandatory security release gates (Task 11)
- [ ] Applicable OWASP ASVS Level 2 and selected higher-assurance controls mapped to evidence in SECURITY-PLAN.md.
- [ ] MFA, recovery, session revocation, CSRF and role/object authorization tested.
- [ ] Malicious input, request limits, WAF/origin restrictions, TLS/CSP and private cache isolation verified.
- [ ] Upload quarantine/scanning tested if enabled; otherwise uploads disabled.
- [ ] Dependency, secret, static and authorized staging dynamic scans reviewed; no unresolved exploitable high/critical findings.
- [ ] Incident response, alerting and isolated backup restore tested; residual risks reviewed with client.
