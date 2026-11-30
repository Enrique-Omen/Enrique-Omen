<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Terminal: Enrique López Salazar, builds LLM agents, León Mexico, open to remote roles" src="assets/header-dark.svg" width="100%">
</picture>

I build LLM agents and the tests that keep them honest. I started programming in 2024. Before that I spent seven years in sales and client work in my family's leather business, so I am used to talking to the person who pays.

I run [**OMEN**](https://omen-it.tech), a software and AI lab in León, Mexico. OMEN is in Anthropic's Claude for Startups program and in Cartesia Startups.

**Open to remote roles:** Forward Deployed, AI and agents engineering. León, Mexico, UTC-6, good overlap with U.S. hours. English and Spanish.

## Public projects

| Project | What it is |
|---|---|
| [**MAGI**](https://github.com/Enrique-Omen/magi) | A tiny judge for closed-choice decisions, plus a scorer that tests whether its probabilities can be trusted. Rust and Python, synthetic data. |
| [**llm-eval-harness**](https://github.com/Enrique-Omen/llm-eval-harness) | Runs a prompt or agent against a golden set, scores it with simple checks and fails the build when a change breaks a case that used to pass. Replay mode runs offline with no API keys. |
| [**Settle**](https://github.com/Enrique-Omen/settle) | Accounts-receivable agent that prices every outreach and skips the ones that would lose money. Hackathon project, seeded demo data. |
| [**vault-capture**](https://github.com/Enrique-Omen/vault-capture) and [**vault-triage**](https://github.com/Enrique-Omen/vault-triage) | iOS Share Sheet to a self-hosted FastAPI that saves content as Markdown, then scripts that classify it and a local search over the result. |

## Try it

- [What of your company is visible from the internet](https://omen-it.tech/demos/superficie-expuesta/): type a domain and see which of about 40 common subdomains resolve in public DNS. ULTRON, passive mode only.
- [Aguinaldo calculator](https://omen-it.tech/herramientas/aguinaldo/): Mexican year-end bonus with income tax. Free, no sign-up, runs in the browser.

## Freelance work

I build and run software for small businesses. Some of it:

- **Tax compliance on AWS.** LLM agents check Mexican tax IDs (RFC) against the SAT. Python, PostgreSQL with 59 versioned migrations, Docker, EC2. In production since November 2026, 682 automated tests.
- **Video understanding.** A pipeline that writes a structured summary per short video. I compared Gemini, Claude and NVIDIA NIM on the same five videos. Gemini is the main model, Claude the fallback.
- **Customer-intake assistant.** The model suggests what to save, my code decides, and a person confirms before anyone is contacted. Runs on Cloudflare Workers. Its earlier FastAPI version moved across three LLM providers with no downtime, at about $0.008 per conversation.

## How I work

- Anything an agent does with money, identity or outgoing email waits for a person to approve it.
- A result is not done until a separate check has tried to break it.
- I run coding agents on Claude Code with skills and hooks of my own.

## Stack

Python, TypeScript, Rust, FastAPI, PostgreSQL, Docker, AWS, Cloudflare Workers, Claude API. Also: Gemini, NVIDIA NIM, RAG with pgvector, MCP, Terraform, Kubernetes, Azure, Go, Java.

## Find me

[LinkedIn](https://linkedin.com/in/enrique-lopez-salazar)
