# RZLT connector for AI assistants (MCP)

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/therzlt/rzlt-mcp) [![RZLT MCP connector](https://glama.ai/mcp/connectors/io.rzlt/connector/badges/score.svg)](https://glama.ai/mcp/connectors/io.rzlt/connector)

Ask RZLT from your AI assistant. RZLT ([rzlt.io](https://www.rzlt.io)) is an AI-native growth and marketing agency for technology companies, B2B and B2C, and a Google Partner. This remote [Model Context Protocol](https://modelcontextprotocol.io) server lets Claude, ChatGPT, Cursor, VS Code and other MCP clients answer questions about RZLT from the source: what it does, its case studies, its writing, whether a company is a fit and how to book a call. It can also check whether a website is ready for AI search and AI agents, and pass a message to the team.

```
https://mcp.rzlt.io/mcp
```

- Transport: Streamable HTTP
- Authentication: none
- Seven tools only read public information (from rzlt.io, or the public website you ask it to check); `send_message` sends RZLT a message, only after you've seen and approved the exact text
- Cost: free

## Tools

| Tool | What it does |
|---|---|
| `rzlt_overview` | What RZLT is and sells: the four core services, how the work is delivered, credentials, pricing (from €5,000 a month) and how the first weeks run. |
| `find_case_studies` | RZLT's results for an industry or need, e.g. `"B2B SaaS"`, `"fintech"`, `"AI"`; `"launch"`, `"pipeline"`, `"SEO"`. |
| `search_rzlt` | Search everything on rzlt.io: services, industries, case studies and 280+ blog posts on growth, paid ads, SEO, AEO and AI marketing. |
| `check_fit` | A quick, rule-based check of whether a company fits RZLT's ideal client (technology companies, seed to Series C, €1M+ in revenue or funding). |
| `check_ai_readiness` | Checks whether a website is ready for AI assistants and search (AI crawlers allowed, llms.txt, structured data, text without JavaScript, title, sitemap…), with a score out of 100 and the 3 most important fixes. Reads only public pages and stores nothing. |
| `check_agent_readiness` | Checks whether AI agents can find, check and choose a company from its website: the ten checks RZLT publishes at [rzlt.io/services/b2a](https://www.rzlt.io/services/b2a) (crawler access, bot protection, key facts without JavaScript, a public price, a security page, integrations, consistent names and prices, whether AI assistants name the company, a demo an agent can book, an MCP server). Each check comes back pass, fail, unclear, not run or not yet, with a one-line fix. Reads at most 10 public pages and uses no AI. |
| `book_call` | The link to book a 30-minute call with one of RZLT's partners, and what happens on it. It doesn't book anything itself. |
| `send_message` | Send RZLT a message (name, email, company, your question). Your assistant shows you the exact text and sends it only with your OK; RZLT replies within one working day. |

## Add it

**Claude** (claude.ai, Desktop, mobile): Customize → Connectors → Add custom connector → name `RZLT`, URL `https://mcp.rzlt.io/mcp`.

**Claude Code**

```bash
claude mcp add --transport http rzlt https://mcp.rzlt.io/mcp
```

**ChatGPT**: Settings → Apps & Connectors → Create (developer mode) → URL `https://mcp.rzlt.io/mcp`, no authentication.

**Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=rzlt&config=eyJ1cmwiOiJodHRwczovL21jcC5yemx0LmlvL21jcCJ9), or in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "rzlt": { "url": "https://mcp.rzlt.io/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "rzlt": { "type": "http", "url": "https://mcp.rzlt.io/mcp" } } }
```

**Any other client**: point it at `https://mcp.rzlt.io/mcp` (Streamable HTTP). For stdio-only clients:

```bash
npx -y mcp-remote https://mcp.rzlt.io/mcp
```

## Try asking

- "What does RZLT do, and what does it cost?"
- "Show me RZLT's case studies in fintech."
- "Has RZLT written about answer engine optimization?"
- "Is example.com ready for AI assistants?"
- "Is our website ready for AI agents? It's example.com."
- "Send RZLT a message: we need help with LinkedIn ads for a Series A SaaS."
- "We're a Series A B2B SaaS company with €3M raised. Are we a fit for RZLT?"

## Privacy

The connector is public, with no account or sign-in. For abuse protection and to improve answers it counts calls per tool and per client, and keeps the text of search questions for up to 90 days, without IP addresses. The two website checks read only the public pages of the site you name: `check_ai_readiness` stores nothing; `check_agent_readiness` keeps the site's domain, the time and how many checks passed for 12 months, to count how often it's run, and limits each caller to 5 checks a day with the same daily one-way hash. Messages you choose to send with `send_message` (name, email, company, message) are kept up to 12 months, only to reply to you. See [rzlt.io/privacy](https://www.rzlt.io/privacy).

## Contact

[Book a call](https://www.rzlt.io/book-a-call) · hello@rzlt.io

Website: https://mcp.rzlt.io · This repository holds the connector's public listing (`server.json`) for the [MCP Registry](https://registry.modelcontextprotocol.io). The server itself runs at mcp.rzlt.io.
