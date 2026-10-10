# 🎧 SupportForge MCP — Autonomous Customer Support Engineering

[![MCP](https://img.shields.io/badge/MCP-Server-blue)](https://modelcontextprotocol.io)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-orange)](https://workers.cloudflare.com)
[![Smithery](https://img.shields.io/badge/Smithery-100%2F100-brightgreen)](https://smithery.ai)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**You're drowning in tickets — and every "solution" is a $50-150/agent/month tool that doesn't fix the leak.** The founder still answers half the inbox. The same 20 questions arrive daily. The chatbot enrages customers. The team is burning out. Support is a cost center negotiating its budget from weakness. SupportForge turns it into an engineered system: 40% product fixes, 30% self-service, 20% systems, 10% heroics.

**SupportForge** is a 5-tool MCP server covering the full customer-support discipline: support stack architecture, knowledge bases that actually deflect, AI automation done honestly (resolution, not deflection theater), response systems for the hardest conversations, and the metrics + team scaling that survive growth.

🔗 **Live endpoint:** `https://supportforge-api.agentweb-hub.workers.dev/mcp`
🏠 **Full 53-server catalog:** [MCP Hub](https://mcp-hub.agentweb-hub.workers.dev)

---

## 🛠️ Tools

| Tool | What it does |
|------|--------------|
| `autonomous_support_architect` | **Master 1-shot engine** — stage diagnosis (founder → first hire → team → scale), channel strategy matrix, ticket-driver taxonomy & the 90-day drowning-to-engineered roadmap |
| `engineer_knowledge_base_deflection` | KB taxonomy from real ticket drivers, answer-first article craft, findability (search, SEO, in-app surfacing, honest contact-page deflection) & AI-readiness so your bot stops hallucinating |
| `design_ai_support_automation` | The honest AI playbook: green/yellow/red automation zones, escalation architecture with state transfer, grounding guardrails & the measurement truth (resolution vs deflection theater) |
| `build_response_systems` | Macro libraries with personalization slots, tone & voice guides with before/after rewrites, difficult-conversation playbooks (refunds, anger, outages, graceful no) & keepable SLA architecture |
| `scale_support_metrics_team` | The 4 metrics that matter (incl. tickets-per-customer), capacity & hiring-trigger math, predictive hiring + 30-day onboarding, burnout prevention & the product feedback loop |

---

## ⚡ Quick Start

Add to your MCP client (Cursor, Claude Code, Windsurf, or any MCP-compatible agent):

```json
{
  "mcpServers": {
    "supportforge": {
      "url": "https://supportforge-api.agentweb-hub.workers.dev/mcp"
    }
  }
}
```

Then ask your agent things like:

- *"We get 400 tickets/month and the founder answers half — architect our support"*
- *"Design a knowledge base that actually deflects our top ticket drivers"*
- *"What should our AI bot handle, and what must stay human?"*
- *"Write the SLA structure we can actually keep, and the angry-customer playbook"*

---

## 💰 Pricing

**Start free — 10 requests/day, no signup, no card.**

| Tier | Price | What you get |
|------|-------|--------------|
| **Freemium** | $0 | 10 requests/day, all 5 tools |
| **Single Tool Pro** | $7.99 lifetime | Unlimited SupportForge requests |
| **All-Access Suite** | $14.99 lifetime | Unlimited requests across **all 53 MCP servers** |

### 🛒 Gumroad (PayPal & Cards)

👉 **[Get Pro on Gumroad](https://amygraphics.gumroad.com/l/mcp-pro)** — instant license delivery.

### ⚡ Solana USDC (instant, borderless)

Send $7.99 (single) or $14.99 (suite) USDC to:

```
8sDLX3okSV974wdjdeKhN9uWLZDr45DeGCJ28zgTLEdJ
```

Then verify: `POST https://supportforge-api.agentweb-hub.workers.dev/verify-solana` with `{"signature":"<tx_signature>"}`.

---

## 🏗️ Architecture

- **Runtime:** Cloudflare Workers (global edge, ~0ms cold starts)
- **Protocol:** MCP via streamable HTTP (`/mcp`), JSON-RPC 2.0
- **Spec:** protocol `2024-11-05`, full `inputSchema` + `outputSchema` + annotations on every tool
- **Health:** `GET /health`

## 🌐 More MCP Servers

SupportForge is part of a 53-server autonomous MCP suite — SEO, databases, security, email deliverability, local SEO, video, design, courses, agencies and more:

👉 **[Browse the full MCP Hub](https://mcp-hub.agentweb-hub.workers.dev)**

## 📄 License

MIT — build freely.
