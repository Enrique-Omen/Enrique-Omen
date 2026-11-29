<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Terminal: Enrique López Salazar, builds LLM agents, León Mexico, open to remote roles" src="assets/header-dark.svg" width="100%">
</picture>

I build LLM agents and the tests that keep them honest. I started programming in 2024. Before that I spent seven years in sales and client work in my family's leather business, so I am used to talking to the person who pays.

**Open to remote roles:** Forward Deployed, AI and agents engineering. León, Mexico, UTC-6, good overlap with U.S. hours. English and Spanish.

## Now building

| Project | What it is | Status |
|---|---|---|
| [**llm-eval-harness**](https://github.com/Enrique-Omen/llm-eval-harness) | Runs a prompt or agent against a golden set, scores it with simple checks (exact, regex, JSON Schema, LLM judge) and fails the build when a change breaks a case that used to pass. Replay mode runs offline with no API keys. Anthropic and Gemini providers. | Public |

## Other public projects

- [**settle**](https://github.com/Enrique-Omen/settle): autonomous accounts-receivable agent with Twilio voice and Stripe Connect. Hackathon, about a week. It verifies webhook signatures before touching the ledger.
- [**vault-capture**](https://github.com/Enrique-Omen/vault-capture) → [**vault-triage**](https://github.com/Enrique-Omen/vault-triage): iOS Share Sheet to a self-hosted FastAPI, Whisper and an LLM that classifies what I save.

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

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Cloudflare](https://img.shields.io/badge/-Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Claude](https://img.shields.io/badge/-Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white)

Also: Gemini, NVIDIA NIM, RAG with pgvector, MCP, Terraform, Kubernetes, Azure, Go, Java.

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Enrique-Omen/Enrique-Omen/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Enrique-Omen/Enrique-Omen/output/github-contribution-grid-snake.svg">
  <img alt="Contribution graph with a snake eating the commits" src="https://raw.githubusercontent.com/Enrique-Omen/Enrique-Omen/output/github-contribution-grid-snake.svg" width="100%">
</picture>

## Find me

[LinkedIn](https://linkedin.com/in/enrique-lopez-salazar)
