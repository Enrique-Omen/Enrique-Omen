<h1 align="center">Enrique López Salazar</h1>

<p align="center">
  <b>AI &amp; Backend Engineer</b> · Founder of <a href="https://omen-it.tech">OMEN</a><br/>
  León, Guanajuato, México (UTC−6, full overlap with US Central)
</p>

<p align="center">
  <a href="https://omen-it.tech">omen-it.tech</a> ·
  <a href="https://linkedin.com/in/enrique-lopez-salazar">LinkedIn</a> ·
  <a href="mailto:enrique-ai@omen-it.tech">enrique-ai@omen-it.tech</a>
</p>

---

There is an LLM agent answering visitors on **[omen-it.tech](https://omen-it.tech)** right now. It streams
its replies over SSE, extracts the visitor's details mid-conversation behind a deterministic persistence
gate, and hands the lead to a human for confirmation over WhatsApp before anything is written down. It
costs about **$0.008 per conversation**. I designed it, shipped it, and I administer the server it runs on.

I don't prototype agents and hand them off. I operate them in production, on Linux infrastructure I harden
myself — and when the economics changed, I migrated its LLM provider three times (Groq → Gemini → DeepSeek)
with surgical changes and no downtime.

### What I run

- **[OMEN concierge](https://omen-it.tech)** — production AI lead capture. FastAPI, streaming chat over SSE,
  LLM field extraction gated by deterministic rules, human-in-the-loop confirmation over WhatsApp,
  transactional email. Front-end: **[omen-landing](https://github.com/Enrique-Omen/omen-landing)**.
- **[Settle](https://github.com/Enrique-Omen/settle)** — an autonomous accounts-receivable agent. It ranks
  overdue B2B invoices by expected recovery, picks the cheapest channel that is likely to work (email, SMS,
  or an AI voice call over Twilio), pays for its own usage from a live ledger, and takes a success fee through
  Stripe Connect — and skips outreach entirely when chasing costs more than it recovers. Built solo in about a
  week for the NVIDIA × Stripe × Nous Research hackathon.
- **Vault** — an unattended knowledge pipeline, 500+ items and running:
  **[vault-capture](https://github.com/Enrique-Omen/vault-capture)** (iOS Share Sheet → self-hosted FastAPI →
  clean Markdown in a git-backed vault) feeds
  **[vault-triage](https://github.com/Enrique-Omen/vault-triage)** (scheduled LLM classification, enrichment,
  Whisper transcription, daily digest — fail-soft and idempotent, so a bad run never loses an item).
- **Asuka** — a 24/7 personal-agent platform on my own VPS: WhatsApp bridge (Node.js / Baileys), LLM planner,
  systemd-hardened services with seccomp, and a strict pull-only trust model between hosts.

Through OMEN I've also delivered three client platforms end-to-end — e-commerce, school cafeteria ordering,
and fitness coaching.

### Security is a design constraint, not a final layer

Strict Content-Security-Policy with no inline scripts, layered rate limiting (nginx + application), TLS,
UFW/fail2ban, least-privilege service accounts, and systemd sandboxing with seccomp — from the first commit,
not bolted on before launch.

### Stack

`Python` · `FastAPI` · `SSE` · `Node.js` · `JavaScript` · `React` · `HTMX` · `SQLite` · `Linux (Ubuntu)` ·
`nginx` · `systemd / seccomp` · `Git` ·
`LLM APIs (Anthropic · Gemini · DeepSeek · Groq · NVIDIA)` · `Whisper` · `Stripe / Stripe Connect` · `Twilio`

---

<p align="center">
  <i>Open to remote roles and consulting work.</i> ·
  <a href="mailto:enrique-ai@omen-it.tech">enrique-ai@omen-it.tech</a>
</p>
