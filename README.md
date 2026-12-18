<p align="center">
  <a href="https://mcp.rzlt.io"><img src="assets/banner.png" alt="Your free MCP for AI marketing: free GEO and AEO checks, inside your AI assistant. RZLT's remote MCP server scores what AI can read on your website out of 100 and emails you the fix list." width="100%"></a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=rzlt&config=eyJ1cmwiOiJodHRwczovL21jcC5yemx0LmlvL21jcD9zcmM9Z2l0aHViIn0="><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add RZLT to Cursor" height="32"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=rzlt&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.rzlt.io%2Fmcp%3Fsrc%3Dgithub%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_RZLT-0098FF?style=for-the-badge" alt="Install RZLT in VS Code" height="32"></a>
  <a href="https://mcp.rzlt.io/#connect"><img src="https://img.shields.io/badge/Claude-Add_connector-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Add RZLT to Claude" height="32"></a>
  <a href="https://mcp.rzlt.io/#connect"><img src="https://img.shields.io/badge/ChatGPT-Add_connector-0A0A0A?style=for-the-badge" alt="Add RZLT to ChatGPT" height="32"></a>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.rzlt"><img src="https://img.shields.io/badge/MCP_Registry-io.rzlt%2Fconnector-D2FF00?style=flat-square" alt="Official MCP Registry: io.rzlt/connector"></a>
  <a href="https://glama.ai/mcp/connectors/io.rzlt/connector"><img src="https://glama.ai/mcp/connectors/io.rzlt/connector/badges/score.svg" alt="RZLT on Glama" height="20"></a>
  <a href="https://mcpservers.org/servers/therzlt/rzlt-mcp"><img src="https://mcpservers.org/badge.svg" alt="Listed on mcpservers.org" height="20"></a>
  <img src="https://img.shields.io/badge/version-1.5.0-D2FF00?style=flat-square" alt="Version 1.5.0">
  <img src="https://img.shields.io/badge/auth-none-0A0A0A?style=flat-square" alt="No sign-in">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0A0A0A?style=flat-square" alt="MIT licence"></a>
</p>

# Your free MCP for AI marketing

**Free GEO & AEO checks, inside your AI assistant.** See what ChatGPT, Claude, Perplexity and AI agents can read on your website, get a score out of 100 and the fixes that matter most, and the full fix list by email, without leaving the chat you already work in.

This is RZLT's free, remote [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server for Claude, ChatGPT, Cursor, VS Code and any other MCP client. RZLT ([rzlt.io](https://www.rzlt.io)) is an AI-native growth and marketing agency and a Google Partner. The 9 tools: two website checks (GEO & AEO readiness and agent readiness), the full report by email, and straight answers about RZLT's services, case studies, writing and pricing.

```
https://mcp.rzlt.io/mcp
```

Free · no account, key or sign-in · Streamable HTTP · nothing is sent without your OK

<!-- Screenshot or short GIF of the connector in Claude goes here (assets/claude-demo.gif), once recorded. -->

## Add it in one minute

| Client | How |
|---|---|
| **Cursor** | Click **Add to Cursor** above, or add to `~/.cursor/mcp.json`: `{ "mcpServers": { "rzlt": { "url": "https://mcp.rzlt.io/mcp?src=github" } } }` |
| **VS Code** (GitHub Copilot) | Click **Install in VS Code** above, or add to `.vscode/mcp.json`: `{ "servers": { "rzlt": { "type": "http", "url": "https://mcp.rzlt.io/mcp?src=github" } } }` |
| **Claude** (claude.ai, Desktop, mobile) | Customize → Connectors → **Add custom connector** → name `RZLT`, URL `https://mcp.rzlt.io/mcp?src=github` |
| **ChatGPT** | Settings → Apps & Connectors → **Create** (developer mode) → URL `https://mcp.rzlt.io/mcp?src=github`, no authentication |
| **Claude Code** | `claude mcp add --transport http rzlt "https://mcp.rzlt.io/mcp?src=github"` |
| **Gemini CLI** | `gemini extensions install https://github.com/therzlt/rzlt-mcp` |
| **Anything else** | Point it at `https://mcp.rzlt.io/mcp` (Streamable HTTP). Clients that only run local servers: `npx -y mcp-remote https://mcp.rzlt.io/mcp` |

Step-by-step pictures for each client: [mcp.rzlt.io](https://mcp.rzlt.io/#connect).

## The 9 tools, by job

### Check your website

| Tool | What it does |
|---|---|
| `check_ai_readiness` | Can ChatGPT, Claude, Perplexity and Google read your site? Checks AI crawlers in robots.txt, noindex, text without JavaScript, structured data, title and description, canonical, one H1, Open Graph, llms.txt and the sitemap. Returns a score out of 100 and the 3 fixes that matter most. |
| `check_agent_readiness` | Can AI agents find, check and choose your company? The ten checks RZLT publishes at [rzlt.io/services/b2a](https://www.rzlt.io/services/b2a): crawler access, bot protection, key facts without JavaScript, a public price, an open security page, named integrations, the same name and prices everywhere, whether assistants name you, a demo an agent can book, and an MCP server. Each comes back pass, fail, unclear or not run, with what was seen and a one-line fix. Reads at most 10 public pages and uses no AI. |
| `email_readiness_report` | Sends you the full agent-readiness report (every check, what was seen and the fix) to the email you type yourself. **Sends something:** only after you ask for it. |

### Learn about RZLT

| Tool | What it does |
|---|---|
| `rzlt_overview` | What RZLT does and sells: the four core services, how the work is delivered, credentials, pricing (from €5,000 a month) and how the first weeks run. |
| `find_case_studies` | RZLT's results for an industry or need, e.g. `"B2B SaaS"`, `"fintech"`, `"maritime"`, `"AI"`; `"launch"`, `"pipeline"`, `"SEO"`. |
| `search_rzlt` | Searches everything on rzlt.io: services, industries, case studies and 280+ articles on growth, paid ads, SEO, AEO and AI marketing. |

### Work with RZLT

| Tool | What it does |
|---|---|
| `check_fit` | A quick, rule-based check of whether a company fits RZLT's ideal client, with the reasons and the services that match the goal. |
| `book_call` | The link to book a 30-minute call with one of RZLT's partners, and what happens on it (a proposal within 48 hours). |
| `send_message` | Sends RZLT a message (name, email, company, your question). **Sends something:** your assistant shows you the exact text first and sends it only with your OK. RZLT replies within one working day. |

## Try asking

- "Is example.com ready for AI agents? Email me the full report."
- "Can ChatGPT and Perplexity read our website? It's example.com."
- "What does RZLT do, and what does it cost?"
- "Show me RZLT's case studies in fintech."
- "Has RZLT written about answer engine optimization?"
- "We're a Series A B2B SaaS company with €3M raised. Are we a fit for RZLT?"
- "Send RZLT a message: we need help with LinkedIn ads for our launch."

## Coming soon

- **Does AI recommend your brand?** Ask the main AI assistants the question your buyers ask, and see whether they name you.
- **You vs up to 10 competitors** in the same AI answers, with the gap list.
- **llms.txt and schema check,** with copy-paste fixes.
- **Book the call inside the chat,** with your OK, instead of a link.
- **More assistants:** the ChatGPT app directory and Meta's Muse.

Star or watch this repository to hear when they ship.

## Privacy and what needs your OK

**Seven tools only read:** public information from rzlt.io, or the public website you ask it to check. **Two send something, and only when you ask:**

| Tool | What it sends | Your OK |
|---|---|---|
| `send_message` | Your message to RZLT's team inbox | You see and approve the exact name, email, company and text first |
| `email_readiness_report` | The readiness report to your inbox | Only after you type your own email and ask for it. RZLT's B2A insights only if you also say yes (no by default) |

**What it keeps:** no account data. If you ask for the readiness report by email, Rezolut d.o.o. keeps your email and that report for 12 months, and you can delete it any time from the link in the email. The agent-readiness check keeps only the domain, the time and how many checks passed, for 12 months. For abuse protection and better answers it counts calls per tool and per client, and keeps the text of search questions for up to 24 months, then reduces them to anonymous statistics, without IP addresses. The AI readiness check stores no address. Full policy: [rzlt.io/privacy](https://www.rzlt.io/privacy).

## About this repository

The server runs at [mcp.rzlt.io](https://mcp.rzlt.io); nothing here needs to be installed or built. This repository holds the connector's public listing: `server.json` for the [Official MCP Registry](https://registry.modelcontextprotocol.io) (`io.rzlt/connector`), the Gemini CLI extension (`gemini-extension.json`), the Grok plugin (`.grok-plugin/`), install notes for AI agents ([llms-install.md](llms-install.md)) and the logo.

## Contact

[Book a call](https://www.rzlt.io/book-a-call) · hello@rzlt.io · [rzlt.io](https://www.rzlt.io)

MIT licence.
