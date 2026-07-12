<h1 align="center">Enrique López Salazar</h1>

<p align="center">
  <b>AI &amp; Backend Engineer</b> — I design, ship, and <i>operate</i> autonomous LLM agents in production,<br/>
  on Linux infrastructure I run and harden myself.
</p>

<p align="center">
  <a href="https://omen-it.tech">omen-it.tech</a> ·
  <a href="https://linkedin.com/in/enrique-lopez-salazar">LinkedIn</a> ·
  <a href="mailto:enrique-ai@omen-it.tech">enrique-ai@omen-it.tech</a> ·
  León, Guanajuato, México (UTC−6)
</p>

---

I'm the founder and sole engineer of **[OMEN](https://omen-it.tech)**, a boutique consultancy for
secure software, infrastructure audits, and applied AI. I don't just prototype agents — I keep them
running in production, on servers I administer.

### What I build

- **[OMEN concierge](https://omen-it.tech)** — a production AI lead-capture agent: FastAPI with
  streaming chat over SSE, LLM field extraction gated by deterministic persistence rules,
  human-in-the-loop confirmation over WhatsApp, transactional email. Migrated its LLM provider three
  times (Groq → Gemini → DeepSeek) with zero-downtime surgical changes, at ~$0.008 / conversation.
- **[Settle](https://github.com/Enrique-Omen/settle)** — an autonomous accounts-receivable agent:
  chases overdue B2B invoices by voice (Twilio), collects a success fee through Stripe Connect.
  Built solo in ~1 week for the NVIDIA × Stripe × Nous Research hackathon.
- **Asuka** — a 24/7 personal-agent platform: WhatsApp bridge (Node.js / Baileys), LLM planner,
  systemd-hardened services, and a strict pull-only trust model between hosts.
- **Vault** — an unattended knowledge pipeline: iOS Share Sheet → FastAPI → Whisper transcription
  → LLM triage → daily digest. 500+ items, git-versioned, least-privilege.

### Security is a design constraint, not a final layer

Every service I ship runs behind a strict Content-Security-Policy with no inline scripts, layered
rate limiting (nginx + application), TLS, UFW/fail2ban, and systemd sandboxing with seccomp.

### Stack

`Python` · `FastAPI` · `SSE` · `Node.js` · `Linux (Ubuntu)` · `nginx` · `systemd / seccomp` ·
`LLM APIs (Anthropic · Gemini · DeepSeek · Groq · NVIDIA)` · `Stripe / Stripe Connect` · `Twilio` ·
`SQLite` · `Git` · security hardening

---

<p align="center"><i>Available for remote work and consulting — full overlap with US Central time.</i></p>
