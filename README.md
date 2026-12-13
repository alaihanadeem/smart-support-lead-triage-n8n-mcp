# Smart Support & Lead Triage System (n8n + MCP)

A dual-workflow **n8n** automation system that ingests incoming customer and lead inquiries via webhook, classifies intent and urgency with a structured-output AI agent, routes requests through a `Switch` node, and grounds responses using a **Model Context Protocol (MCP)** server connected to Google Sheets.

## Architecture Overview

1. **Smart Support & Lead Triage Agent (`workflows/smart-support-lead-triage-agent.sanitized.json`)**
   - Receives `POST` inquiries on the `triage-agent` webhook (`Inbound Inquiry Webhook`).
   - Normalizes `sessionId`, `senderName`, `senderEmail`, and `userMessage` (`Normalize Input Fields`).
   - Runs `AI Triage Agent` (`gpt-4o-mini`) with `Conversation Memory`, `MCP Client Tool`, and `Structured Output Parser` to return `category` (`sales_lead`, `technical_support`, `billing_urgent`, `general`), `priority` (`high`, `medium`, `low`), `requiresHumanReview`, `summary`, `suggestedReply`, and `confidenceScore`.
   - Routes outputs via `Route by Priority & Intent` into:
     - **Escalate to Human** (`priority == "high"` or `requiresHumanReview == true`) $\rightarrow$ `Human Escalation Handler` (`ESCALATED_TO_HUMAN_QUEUE`)
     - **Qualified Lead** (`category == "sales_lead"`) $\rightarrow$ `Sales Lead Handler` (`LOGGED_TO_CRM_AND_DRAFTED_REPLY`)
     - **Fallback / Standard** $\rightarrow$ `Standard Support Handler` (`AUTO_RESOLVED_STANDARD_SUPPORT`)
<img width="1917" height="836" alt="triage-agent-workflow" src="https://github.com/user-attachments/assets/2d6c7785-6447-4250-a737-ae73f5792a7c" />

2. **Support Knowledge MCP Server (`workflows/support-knowledge-mcp-server.sanitized.json`)**
   - Triggered via `MCP Server Trigger1` (`support-knowledge-mcp`).
   - Exposes `Company FAQ Sheet Lookup` (reads FAQ and pricing rows from a Google Sheet) and `Pricing & Refund Calculator1` (calculator tool for quotes, discounts, and refunds).
<img width="1917" height="856" alt="mcp-server-workflow" src="https://github.com/user-attachments/assets/541b89ea-ade9-458e-b71c-3a918d67ec0f" />

## Repository Structure

- `README.md` — Project overview, architecture, and setup guide
- `.env.example` — Placeholder configuration values (no secrets or live IDs)
- `workflows/` — Sanitized n8n workflow JSON exports
- `docs/` — Detailed node flow, routing rules, MCP tool behavior (`architecture.md`), and sanitized sample webhook payloads (`sample-requests.json`)

## Setup & Testing

1. Import both JSON files from `workflows/` into your n8n instance.
2. In **Support Knowledge MCP Server**, link your Google Sheets OAuth2 credential and select your FAQ/pricing spreadsheet and sheet tab.
3. In **Smart Support & Lead Triage Agent**, connect your OpenAI chat model credential and update `MCP Client Tool` (`sseEndpoint`) to point to your active MCP server endpoint.
4. Activate both workflows and send the payloads in `docs/sample-requests.json` to your `triage-agent` webhook URL to verify routing and tool calls.

## Related Credentials

- **n8n Course: No Code AI Agent Builder** — Simplilearn (Credential ID: `11159522`, Dec. 2026)
- **Introduction to Model Context Protocol** — Claude Academy (Dec. 2026)
