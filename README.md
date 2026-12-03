# n8n AI Agent with Human Fallback (demo)

A **production-maturity pattern** for AI customer-response automation in [n8n](https://n8n.io): an AI agent
answers WhatsApp and email questions from a Notion knowledge base, and **automatically escalates to a human**
by email whenever the AI can't produce a confident answer. This is a **sanitized demo template** (mock
credentials, no real data) of a reliability pattern used in live client automations.

> Public demo — the real system runs private on self-hosted infra. No secrets, no real data in this repo.

## What it does
- **Two intake channels** — WhatsApp (webhook) and Gmail (trigger) — normalized into one shape.
- **Knowledge lookup** — reads reference data (e.g. tours/FAQ/policies) from a Notion database.
- **AI-generated reply** — an LLM (GPT) drafts an answer grounded in the Notion data.
- **Validity check** — an `IF` node checks whether the AI actually produced a non-empty answer.
- **Human fallback** — if the AI's answer is empty/invalid, the workflow emails a human agent with the
  original message and sender so a person can step in — **the AI never silently fails**.
- **Reply delivery** — sends the AI's answer back over WhatsApp or email once validated.

## Architecture
```
WhatsApp Webhook ─┐
                  ├─▶ Normalize Input ─▶ Get Notion Data ─▶ AI Generate Reply ─▶ Valid response?
Gmail Trigger ─────┘                                                                 │
                                                        ┌────────────────────────────┴───────────┐
                                                   yes: Send to customer          no: Notify human agent
```
9 nodes: 2 triggers → normalize → Notion read → LLM → validity gate → send / escalate.

## Stack
n8n · OpenAI (GPT) · Notion · WhatsApp (HTTP API) · Gmail (send + trigger) · Email (human notification)

> The LLM step is OpenAI-compatible, so any provider can plug in. My production bots run GLM-5.3-flash through Ollama Cloud.

## Run it
1. Import `workflow.json` into your n8n.
2. Set your own credentials in n8n's Credentials manager (this template ships none).
3. Point `databaseId` in "Consultar Notion Tours" at your own Notion database.
4. Set the human-fallback recipient in "Notificar agente humano" (currently `you@example.com` placeholder)
   to whoever should receive escalations.
5. Connect your WhatsApp send channel (swap the HTTP Request node for your provider) and Gmail account.
6. Activate. Ask a question the knowledge base can't answer to see the human-fallback email fire.

## Notes
- The "validity check" is intentionally simple (empty-response detection) — extend it with confidence
  scoring, keyword checks, or a second LLM-as-judge call for stricter gating.
- This pattern is the reliability layer that makes AI customer-response automations safe to run
  unattended: nothing goes unanswered, a human always gets looped in on the edge cases.

## License
MIT — use it, fork it, build on it.

— **Mateo Camargo** · AI Automation Engineer · [LinkedIn](https://linkedin.com/in/mateo-camargo) · [site](https://mateo-camargo.com)
