<h1 align="center">Federico Fernández García</h1>

<p align="center">
  <strong>Systems Engineer — AI Agents, Backends & Infrastructure</strong><br/>
  Buenos Aires, Argentina
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/federico-fernandez-garcia-8297bb2b6">LinkedIn</a> ·
  <a href="https://fernandezfederico1899-hue.github.io/ccna-sin-vueltas/">CCNA sin vueltas</a>
</p>

---

### About

I build systems that have to work every single day, and then I keep them running.

Self-taught. My range is unusual on purpose: I design **AI agents that talk to real
customers over WhatsApp**, write the **Python backends** they depend on, ship the
**Next.js apps** people log into, and administer the **network and Microsoft 365 tenant**
underneath. When something breaks at 2 AM, there is no other team to escalate to — so I
learned to build things that don't.

What I actually do best: walk into a system I didn't write, read all of it, and come back
with the root cause and the evidence. Not a theory.

My work spans:

- **AI Agents** — Conversational agents in production across WhatsApp, Instagram and
  Messenger. Dual-engine architecture: an LLM planner over a flow graph backed by a
  deterministic state machine, a guardrail bank, rule validators with autofix, and a
  kill switch per module. They sell, they book meetings, and they hand off to humans
  when they should.
- **Backends** — Python and FastAPI over PostgreSQL. Versioned external contracts,
  token auth, rate limiting, migrations against live databases, and test suites in the
  thousands.
- **Full Stack** — Next.js App Router, TypeScript, Prisma and Drizzle, Auth.js with
  Entra ID SSO, offline-first PWAs. Deployed on Vercel.
- **Infrastructure & IT** — Linux VPS, PM2, systemd, nginx. Microsoft 365 for 130+
  seats: Exchange Online, Entra ID, SharePoint via Graph. Multi-site networks with
  unified controllers, DPI, ACLs and DNS filtering.
- **Auditing** — Full reads of unfamiliar repositories, incident forensics, and security
  reviews. Findings reported with evidence, not guesses.

---

### Featured work

Most of what I build is private client work, so what follows are descriptions, not links.
The exception is public and you can read it right now.

<table>
<tr>
<td width="50%" valign="top">

#### [CCNA sin vueltas](https://fernandezfederico1899-hue.github.io/ccna-sin-vueltas/)

A 29-module CCNA 200-301 study site in Spanish, written from zero because everything I
found assumed exactly what I didn't know yet. Interactive subnet calculator, an infinite
practice generator, 14 worked subnetting exercises, and a 60-question mock exam weighted
by the official domains. Every subnetting answer verified against Python's `ipaddress` —
250 generated exercises, 250 correct.

`HTML` `JavaScript` `Python` `SVG` `Zero dependencies`

</td>
<td width="50%" valign="top">

#### WhatsApp Sales Agents

Five conversational agents live in production for a consumer goods distributor. The main
one runs on a dual-brain design: a monolithic prompt engine handles open conversation
while an LLM planner walks a flow graph for structured sales journeys, with a
deterministic fallback so the agent never drops a customer mid-thread.

`Python` `FastAPI` `Anthropic API` `PostgreSQL` `ChromaDB` `Baileys`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### B2C Ecommerce

Storefront taken from empty repo to a real paid order: catalog, live courier quoting,
payment provider integration, webhook reconciliation and fulfillment records. Validated
end to end in production behind a one-shot test lane with its own kill switch, so the
first real charge couldn't leak into the live store.

`Next.js` `TypeScript` `Firebase` `Mercado Pago`

</td>
<td width="50%" valign="top">

#### GPS Attendance PWA

Clock-in app for 100+ field employees across active construction sites. Geofence
validated server-side with Haversine, server-authoritative timestamps, offline-first with
IndexedDB and deferred sync, and an automated daily report to HR. Installable by link,
no app store.

`Next.js` `Serwist` `Drizzle` `PostgreSQL` `Vitest`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Engineering Portals

Four internal portals in production for an industrial company: Gantt planner, construction
document control, reporting, and a support desk that ingests tickets automatically from
corporate forms through the Graph API.

`Next.js` `Prisma` `Auth.js` `Entra ID` `Neon`

</td>
<td width="50%" valign="top">

#### Compliance Automation

Scheduled bot that scrapes a third-party compliance portal across six construction
projects, diffs against persisted state — with backup and corruption recovery so a bad
read never fires a false alarm — and emails only what actually changed.

`Python` `Playwright` `PM2` `SMTP`

</td>
</tr>
</table>

---

### Stack

**Languages** · Python · TypeScript · SQL
**Backend** · FastAPI · SQLAlchemy · Alembic · pytest · Node.js
**Frontend** · Next.js · React · Tailwind · Prisma · Drizzle
**AI** · Anthropic API · agent design · RAG · guardrails · prompt caching
**Data** · PostgreSQL · Supabase · Neon · Redis
**Infra** · Linux · PM2 · systemd · nginx · Vercel · Firebase
**Corporate IT** · Microsoft 365 · Exchange · Entra ID · Graph · Omada · VPN · DNS
**ERP** · Odoo

---

### Credentials

**Odoo — Project Leader Onboarding**, Certificate of Completion (July 2026)
**Cisco CCNA 200-301** — in preparation
Everything else: self-taught, on systems that were already in production.
