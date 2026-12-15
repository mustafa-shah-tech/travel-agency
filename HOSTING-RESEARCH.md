# Hosting compatibility research — Task 12
2026-12-15 | Public vendor documentation reviewed; no purchase, deployment or live environment test.
## Decision
Retain Astro/React, Express on Node.js 24 LTS and MariaDB. Budget candidate HosterPK Plan III plus Cloudflare edge; security-first fallback Hostinger KVM 2 (or equivalent managed VPS with named maintenance owner). Shared hosting is NOT approved until mandatory origin isolation, runtime, recovery and security gates pass. VPS gives more configuration control but adds patching, monitoring and operational responsibility; not inherently secure. Prefer client-owned accounts with delegated least privilege.
## Published prices
HosterPK Node.js page: Plan I PKR 5,470/year, 1 GB disk/2 GB RAM/1 CPU; II 7,080/year, 2 GB/3 GB/1 CPU; III 8,610/year, 3 GB/4 GB/2 CPU; IV 12,500/year, 5 GB/5 GB/3 CPU. Plan III 5 websites, 10 DBs, 250k inodes. Advertised resource allowances not dedicated resources or load-test evidence. Regular listed annual price is renewal basis per provider FAQ; verify invoice, taxes, domain and future pricing. Dallas USA shared location; measure Pakistan latency after approval.
Hostinger Pakistan VPS page: KVM 1 1 vCPU/4 GB/50 GB NVMe, PKR 50,376 upfront for 24 months (2,099/mo equivalent), renewal 3,399/mo for 24 months = 81,576. KVM 2 2 vCPU/8 GB/100 GB, 64,776 upfront for 24 months (2,699/mo), renewal 4,099/mo for 24 months = 98,376. Weekly backups advertised; insufficient alone for proposed daily recovery. Check available region, management responsibilities, taxes, domain eligibility and renewal at checkout. These are public list/promotional prices, not client terms.
Cloudflare Free $0; Pro $240/year billed annually or $25/month ($300/year equivalent). Free managed rules subset, five custom rules, one rate-limit rule, sampled events; Pro broader managed and OWASP rules and 20 custom rules. Free Turnstile available; verify tokens on server and provide accessible fallback. Neither Free nor Pro provides Cloudflare malicious upload detection (enterprise add-on); application scanner or disable uploads. Domain, SMTP, external backups, monitoring and administration costs additional; no binding quote. Do not assume free domain or renewal; obtain registrar-specific first-year and renewal quote after name chosen. No currency conversion or tax estimate.
## Compatibility and provider questions
| Gate | Shared HosterPK evidence | VPS fallback |
|---|---|---|
| Node 24/Express/MariaDB | advertised cPanel Node 24, Express, MariaDB, Git/npm | install supported patched runtime/DB; test |
| Astro SSR + admin deep links | unverified middleware/Passenger routing, native module support | configure reverse proxy and process service; test |
| Database | MariaDB advertised; exact version, InnoDB/check constraints, DB limits, privileges and backup grants unverified | local private DB, separate users; test |
| Origin isolation | unverified: can host enforce tenant-specific mTLS or supported outbound tunnel without public bypass? | tunnel or dedicated mTLS origin with firewall; test direct-IP/host bypass |
| Security | verify host patching, tenant isolation, process UID, env secrets, SSH, logs, throttling, scanner and egress | assign operator, firewall, non-root service, patch cadence, scanner and monitoring |
| Mail/outbox | verify SMTP ports/quotas, cron minimum interval, lease/restart and logs | dedicated scheduled worker, approved SMTP; confirm outbound ports |
| Backups | verify daily DB/files, independent encrypted copies, retention and isolated restore | vendor weekly snapshots plus separate daily encrypted backup; restore test |
| Capacity | verify actual CPU/RAM/IO/process limits, deployment disk headroom and media quotas | load test KVM 1/2, monitor CPU/RAM/disk; resize if needed |
| Staging | verify separate protected app/database/credentials and rollback | separate isolated environment and credentials |
No vendor contacted. Written confirmation needed for unknown gates; authorized staging tests after client approval. Disable uploads if scanner/quarantine unavailable; if mandatory origin or isolation controls cannot be met choose fallback. No waiver of mandatory release gates.
## Proposed topology
Browser -> Cloudflare proxied DNS/CDN/WAF/DDoS -> validated HTTPS origin (Full strict with dedicated authenticated origin pulls if supported, or outbound-only Tunnel with verified local service and no public bypass) -> reverse proxy/Express -> Astro SSR/public assets + React admin + /api/v1 -> private MariaDB. Worker -> approved SMTP. Separate encrypted backups and restricted monitoring. Cache public static assets only by default; bypass admin/API/auth/session/private responses. Turnstile for public abuse as needed; server-side limits and MFA remain mandatory. No DNS-only alternate origin hostname that bypasses controls. Cloudflare Access optional additional staff gate only after path/API and recovery review; never substitute for app auth. Cloudflare Workers not selected as origin because current Node/MariaDB design would need compatibility/architecture review. No account configuration performed.
## Purchase and handover gates
Confirm client ownership of registrar, Cloudflare, hosting, mail and backups; MFA, recovery and renewal contacts; developer delegated access; no shared passwords. Obtain approved domain availability, itemized first term/upfront and renewal costs, taxes, storage and support terms privately. No purchases before Task 20. After approval test Node patch and native Argon2 dependency, SSR, publish invalidation, admin routing, DB transactions and concurrency, SMTP retries, trusted proxy headers, TLS/origin isolation, rate limits, private caching, backup restore (proposed RPO 24h/RTO 4h), latency from Pakistan, mobile performance and resource saturation. Record actual evidence before production. No runtime checks performed. Task 12 desk research complete; procurement and compatibility testing remain open.
## Sources (accessed 2026-12-15)
- https://www.hosterpk.com/nodejs-hosting
- https://www.hostinger.com/pk/vps-hosting
- https://www.hostinger.com/pk/vps/linux-hosting
- https://www.cloudflare.com/plans/application-services/
- https://developers.cloudflare.com/waf/
- https://developers.cloudflare.com/waf/managed-rules/
- https://developers.cloudflare.com/waf/custom-rules/
- https://developers.cloudflare.com/turnstile/plans/
- https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/
- https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/
- https://developers.cloudflare.com/learning-paths/prevent-ddos-attacks/advanced/prevent-external-connections/
Next Task 13 SEO strategy.
