<h1 align="center">Federico Fernández García</h1>

<p align="center">
  <strong>AI Engineer</strong> — Production Agents · Python Backends · Infrastructure<br/>
  <sub>Buenos Aires, Argentina</sub>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/federico-fernandez-garcia-8297bb2b6"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://fedefernandezgarcia.github.io/ccna-200-301-es/"><img src="https://img.shields.io/badge/CCNA%20sin%20vueltas-0E5A66?style=flat&logo=cisco&logoColor=white" alt="CCNA sin vueltas"/></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p>

---

### About

**AI Engineer** focused on **production agents**, **Python backends**, and the
**infrastructure underneath them**. I design end-to-end systems and then keep them
alive — which in my case means the same person writes the agent's planner, the API
behind it, the portal people log into, and the network it all runs on.

Right now **five agents I built are live in production** for a consumer goods
distributor, selling and booking meetings over WhatsApp, Instagram and Messenger.

Self-taught, on systems that were already in production and couldn't go down while I
learned them. That's why I verify before I claim something runs, and why I only ship
what I can explain.

My work spans:

- **AI Agents & Orchestration** — Dual-engine conversational agents: an LLM planner over
  a flow graph backed by a deterministic state machine, guardrail banks, rule validators
  with autofix, and a kill switch per module
- **Backends** — Python and FastAPI over PostgreSQL: versioned external contracts, token
  auth, rate limiting, migrations against live databases, test suites in the thousands
- **Full Stack** — Next.js App Router, TypeScript, Prisma and Drizzle, Auth.js with Entra
  ID SSO, offline-first PWAs, payment integrations
- **Infrastructure & Corporate IT** — Linux VPS with PM2 and systemd, Microsoft 365 for
  130+ seats, Exchange, Entra ID, SharePoint via Graph, multi-site networks with DPI,
  ACLs and DNS filtering
- **Diagnosis** — Full reads of unfamiliar codebases, incident forensics and security
  audits. I walk into code I didn't write and come back with the root cause and the
  evidence, not a theory

---

### Things I've built

Most of what I build runs behind a client's login, so these are descriptions. The first
two are public and you can open them right now.

<table>
<tr>
<td width="50%" valign="top">

#### [CCNA sin vueltas](https://fedefernandezgarcia.github.io/ccna-200-301-es/)

A 29-module CCNA study site in Spanish. I wrote it because every resource I found
assumed exactly the thing I didn't know yet, and I was reading it tired after work.
It has a subnet calculator, an infinite practice generator and a 60-question mock exam
weighted like the real one. I checked every subnetting answer against Python's
`ipaddress` library — 250 generated exercises, 250 correct.

`HTML` `JavaScript` `Python` `No dependencies`

</td>
<td width="50%" valign="top">

#### [Prode 2026](https://github.com/fedefernandezgarcia/prode-2026)

World Cup pool for a group of friends. The hard part wasn't the app, it was syncing
results from a free-tier football API that sometimes reports a finished match as still
scheduled. The sync job reconciles against the API even when nothing is in its window,
rescues stuck matches, and repairs playoff bracket slots that went stale.

`Next.js 16` `Drizzle` `Neon` `NextAuth` `Vercel Cron`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### WhatsApp sales agents

Five agents in production. The main one has two brains: a prompt engine for open
conversation, and an LLM planner walking a flow graph for structured sales journeys,
with a deterministic fallback so a customer never gets dropped mid-thread. Guardrails,
rule validators and a kill switch per module, because an agent that talks to customers
needs an off button you can actually reach.

`Python` `FastAPI` `Anthropic API` `PostgreSQL` `ChromaDB`

</td>
<td width="50%" valign="top">

#### Attendance PWA for the field

100+ construction workers clocking in from sites, half of them with no signal. Location
checked on the server, never trusted from the phone. Works offline and syncs later.
HR gets one spreadsheet every morning without asking anyone.

`Next.js` `Serwist` `Drizzle` `PostgreSQL`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Four internal portals

Gantt planner, construction document control, reporting and a support desk for an
industrial company with three sites. Tickets arrive on their own from the corporate
forms people already used, so nobody had to change how they ask for help.

`Next.js` `Prisma` `Auth.js` `Entra ID`

</td>
<td width="50%" valign="top">

#### A bot that reads a portal nobody wants to read

Scrapes a compliance portal across six construction projects, diffs against saved
state, and emails only what actually changed. It keeps a backup of that state and
recovers from corruption, because a bad read that fires a false alarm is worse than
no alarm at all.

`Python` `Playwright` `PM2`

</td>
</tr>
</table>

---

### Stack

**Languages** · Python · TypeScript · SQL
**Backend** · FastAPI · SQLAlchemy · Alembic · pytest
**Frontend** · Next.js · React · Tailwind · Prisma · Drizzle
**AI** · Anthropic API · agent design · RAG · guardrails
**Data** · PostgreSQL · Supabase · Neon · Redis
**Infra** · Linux · PM2 · systemd · nginx · Vercel
**Corporate IT** · Microsoft 365 · Exchange · Entra ID · Graph · networking

---

### Credentials

**Odoo — Project Leader Onboarding**, completed July 2026
**Cisco CCNA 200-301** — in preparation; the study site above is mine
Everything else: self-taught, on live systems, with the pager in my hand.
