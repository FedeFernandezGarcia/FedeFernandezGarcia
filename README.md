<h1 align="center">Federico Fernández García</h1>

<p align="center">
  <strong>AI agents in production · Python backends · Infrastructure</strong><br/>
  Buenos Aires, Argentina
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/federico-fernandez-garcia-8297bb2b6">LinkedIn</a> ·
  <a href="https://fernandezfederico1899-hue.github.io/ccna-sin-vueltas/">CCNA sin vueltas</a>
</p>

---

### About

**Right now, five AI agents I designed are selling over WhatsApp to real customers.**
I built them, I deployed them, and I'm the one who gets called when one of them
misbehaves.

I work across the whole stack a company actually runs on: the agent's prompt and its
planner, the FastAPI service behind it, the Next.js portals people log into every
morning, and the Microsoft 365 tenant and network underneath all of it. That range is
the point — nothing sits blocked waiting for another team to get to it.

I'm self-taught, and I learned on systems that were already in production and couldn't
go down while I learned them. That shaped how I work: I verify before I claim something
runs, I only ship what I can explain, and I know precisely where my limits are.

What I'm best at is diagnosis. I walk into code I didn't write, read all of it, and come
back with the root cause and the evidence. Like the case where a company's mail to one
domain kept vanishing — everyone was looking at the mail server; the messages were never
leaving the external provider at all, and I could prove it.

---

### Things I've built

Most of what I build runs behind a client's login, so these are descriptions. The first
two are public and you can open them right now.

<table>
<tr>
<td width="50%" valign="top">

#### [CCNA sin vueltas](https://fernandezfederico1899-hue.github.io/ccna-sin-vueltas/)

A 29-module CCNA study site in Spanish. I wrote it because every resource I found
assumed exactly the thing I didn't know yet, and I was reading it tired after work.
It has a subnet calculator, an infinite practice generator and a 60-question mock exam
weighted like the real one. I checked every subnetting answer against Python's
`ipaddress` library — 250 generated exercises, 250 correct.

`HTML` `JavaScript` `Python` `No dependencies`

</td>
<td width="50%" valign="top">

#### [Prode 2026](https://github.com/fernandezfederico1899-hue/prode-2026)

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
