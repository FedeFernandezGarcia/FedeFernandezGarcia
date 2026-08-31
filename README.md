<h1 align="center">Federico Fernández García</h1>

<p align="center">
  Buenos Aires, Argentina · Self-taught<br/>
  <strong>AI agents, Python backends, and the infrastructure underneath</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/federico-fernandez-garcia-8297bb2b6">LinkedIn</a> ·
  <a href="https://fernandezfederico1899-hue.github.io/ccna-sin-vueltas/">CCNA sin vueltas</a>
</p>

---

### Hi, I'm Fede

My job title depends on the day.

Some days I'm designing an AI agent that sells over WhatsApp — five of them are live
right now, talking to real customers for a beverage distributor. Other days I'm writing
a FastAPI endpoint, migrating a live database, or shipping a Next.js portal. And some
days I'm figuring out why the mail from one domain silently disappears. That one turned
out to be that the messages never left the external provider at all, and I could prove
it with the trace.

I learned all of this on systems that were already in production and couldn't go down
while I figured them out. That leaves marks. I don't claim a system works until I've
checked it that morning. I write down what broke and why. And when something goes
wrong at 2 AM there's no other team to escalate to, so I got good at building things
that don't.

The thing I'm actually best at: walking into code I didn't write, reading all of it,
and coming back with the root cause and the evidence — not a theory.

If you need one person who can go from the LLM prompt down to the router config
without handing off, that's me.

---

### Things I've built

Most of my work is private client code, so these are descriptions rather than links.
The first two are public and you can open them right now.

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
**Cisco CCNA 200-301** — studying, hence the site above
Everything else: self-taught, on production systems, usually under pressure.

<sub>Also: Boca fan. Which is its own kind of on-call rotation.</sub>
