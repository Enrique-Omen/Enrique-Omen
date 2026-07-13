<h1 align="center">Enrique López Salazar</h1>

<p align="center">
  <b>AI &amp; Backend Engineer</b> — I operate LLM agents in production, on Linux infrastructure I harden myself.
</p>

<p align="center">
  <a href="https://omen-it.tech"><img alt="Live demo" src="https://img.shields.io/badge/live_demo-omen--it.tech-0b7285?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/enrique-lopez-salazar"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-enrique--lopez--salazar-0a66c2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:enrique-ai@omen-it.tech"><img alt="Email" src="https://img.shields.io/badge/email-enrique--ai@omen--it.tech-4a5568?style=flat-square&logo=maildotru&logoColor=white"></a>
  <img alt="Location" src="https://img.shields.io/badge/León,_MX-UTC−6_·_full_US_Central_overlap-4a5568?style=flat-square">
</p>

---

An LLM agent is answering visitors on **[omen-it.tech](https://omen-it.tech)** right now. It streams over SSE,
extracts the visitor's details mid-conversation behind a deterministic persistence gate, and hands the lead to a
human on WhatsApp before anything is written down. It costs **~$0.008 per conversation**. I designed it, shipped
it, and I administer the server it runs on.

I don't prototype agents and hand them off. When the economics changed, I migrated that agent's LLM provider
**three times — Groq → Gemini → DeepSeek — with no downtime.**

### Systems I run

| System | What it is | The hard part |
|---|---|---|
| **[OMEN concierge](https://omen-it.tech)** · <sub>[omen-landing](https://github.com/Enrique-Omen/omen-landing)</sub> | Production AI lead capture — FastAPI, SSE streaming chat, human-in-the-loop over WhatsApp | LLM extraction gated by deterministic rules, so the model never decides what gets persisted. **~$0.008/conversation**, 3 provider migrations, zero downtime |
| **[settle](https://github.com/Enrique-Omen/settle)** | Autonomous accounts-receivable agent — Twilio voice, Stripe Connect, live P&L | Unit economics per channel from empirical outcomes: it **skips outreach when chasing costs more than it recovers**. Built solo in ~1 week |
| **[vault-capture](https://github.com/Enrique-Omen/vault-capture)** → **[vault-triage](https://github.com/Enrique-Omen/vault-triage)** | Unattended knowledge pipeline — iOS Share Sheet → FastAPI → Whisper → LLM triage → daily digest | **500+ items, no babysitting.** Fail-soft and idempotent: a bad run never loses or blocks an item |
| **Asuka** <sub>(private)</sub> | 24/7 personal-agent platform on my own VPS — WhatsApp bridge (Baileys), LLM planner | systemd + seccomp sandboxing, pull-only trust model between hosts |

Through **[OMEN](https://omen-it.tech)** I've also delivered three client platforms end-to-end — e-commerce,
school-cafeteria ordering, and fitness coaching.

### Security is a design constraint, not a final layer

Strict CSP with no inline scripts · layered rate limiting (nginx + application) · systemd sandboxing with seccomp ·
UFW/fail2ban · least-privilege service accounts · TLS, DNS and full email auth (SPF/DKIM/DMARC) on domains I run.
From the first commit — not bolted on before launch.

### Stack

| | |
|---|---|
| **Languages** | Python · JavaScript · Bash · SQL |
| **Backend** | FastAPI · SSE · Node.js · SQLite |
| **AI** | LLM APIs (Anthropic · Gemini · DeepSeek · Groq · NVIDIA NIM) · Whisper · agent loops, tool use, structured extraction |
| **Infra** | Ubuntu · nginx · systemd/seccomp · UFW/fail2ban · TLS · DNS/SPF/DKIM/DMARC |
| **Frontend** | React · HTMX · vanilla JS (zero-build) |
| **Payments / Telephony** | Stripe · Stripe Connect · Twilio |

---

<p align="center">
  <i>Open to remote roles and consulting.</i> · <a href="mailto:enrique-ai@omen-it.tech">enrique-ai@omen-it.tech</a>
</p>

<!-- profile README -->
