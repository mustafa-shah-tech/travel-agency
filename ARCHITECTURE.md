# Proposed architecture

Not approved or implemented. Public pages: Home, About, Flight Tickets, Domestic, International, Offers, Group Bookings, Contact, FAQs. Proposed stack: Astro public site with React islands, React/Vite admin, TypeScript, Tailwind, Node.js 24 LTS/Express and MariaDB. See TECH-STACK.md for dynamic content rendering and hosting verification gates. Same-origin API and protected admin portal. Entities: admins, customers, inquiries, inquiry status history, bookings, destinations, offers, testimonials, content, audit events. Foreign keys, UTC timestamps, migrations, minimal PII. Admin manages records and content; public reads only published content. No public price fields. Secrets server-side; TLS, rate limits, secure sessions, password hashing and authorization. Optional flight API excluded pending separate approval.

Task 05 proposal supersedes initial React-only public frontend candidate; client approval and runtime verification remain pending.
