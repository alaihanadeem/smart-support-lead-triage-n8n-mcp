# System Architecture

## Workflows

### 1. Support Knowledge MCP Server
- **Trigger:** `MCP Server Trigger1` (`path`: `support-knowledge-mcp`)
- **Tools:**
  - `Company FAQ Sheet Lookup`: Queries the FAQ and pricing Google Sheet for product, billing, and policy answers.
  - `Pricing & Refund Calculator1`: Handles arithmetic for seat counts, discounts, quotes, and refunds.

### 2. Smart Support & Lead Triage Agent
- **Webhook:** `Inbound Inquiry Webhook` (`POST /triage-agent`, `responseMode: lastNode`)
- **Normalization:** `Normalize Input Fields` maps `body.sessionId` (falling back to `body.email` or `'guest-session'`), `body.name`, `body.email`, and `body.message`.
- **Agent & Guardrails:**
  - `AI Triage Agent` uses `gpt-4o-mini` (`temperature: 0.2`) with `Conversation Memory` keyed by `sessionId`.
  - Instructed to query MCP tools for pricing/billing/policy questions, use the calculator for math, avoid inventing facts, and flag `requiresHumanReview: true` for refunds, security/legal issues, escalations, or missing data.
  - `Structured Output Parser` enforces a consistent JSON response schema.
- **Routing (`Route by Priority & Intent`):**
  - Branch 1 (`Escalate to Human`): `priority === "high"` OR `requiresHumanReview === true`
  - Branch 2 (`Qualified Lead`): `category === "sales_lead"`
  - Fallback (`Standard Support Handler`): Remaining standard inquiries
