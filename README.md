# MCP Server for Lead Data (n8n + Claude)

An **MCP server built in n8n** that lets Claude read and register sales leads for **SolNorte**, a fictional solar panel installer in northern Portugal. Claude connects to the server and answers questions about the leads in natural language, using the real data from a Google Sheet.

It reuses the sheet produced by a [lead qualification agent]([https://github.com/](https://github.com/joaosasantos9-cyber/ai-lead-qualification-agent-n8n)) built earlier, so the two projects form one flow: the agent collects leads, the MCP server lets a person (or any AI client) work with them.

## What it does

Ask Claude things like:

- *"How many leads do we have and how many are hot?"*
- *"Which towns are the hot leads from?"*
- *"Pick the most urgent lead and write a follow-up message for it."*
- *"Register a lead: Ana Ferreira, Gaia, apartment, €60/month, no rush, prefers afternoons."*

Claude decides which tool to call, calls the n8n server, and answers with the real data.

## Tools

| Tool | Type | Description |
|---|---|---|
| `listar_leads` | Read | Returns all leads (date, contact, name, town, property type, monthly bill, timeline, call time, score, summary) |
| `registar_lead` | Write | Appends a new lead to the sheet. Never invents missing data: Claude asks for it first |

## Architecture

```mermaid
flowchart LR
    C[Claude Desktop] -- mcp-remote<br/>Bearer token --> S[MCP Server Trigger<br/>n8n]
    S -. tool .-> L[(listar_leads<br/>Google Sheets)]
    S -. tool .-> R[(registar_lead<br/>Google Sheets)]
```

## Design decisions

- **Two tools, not three.** A separate "summary" tool was left out: with a small dataset Claude counts and filters the list itself, so a third tool would only add surface area.
- **Tool descriptions carry the rules.** The score rules (hot / warm / cold) and the "never invent data" instruction live in the tool descriptions, which is what the model reads to decide how to use them. The server-level instructions describe the business context.
- **Read and write are separate tools**, so the write path can be reviewed and confirmed on its own. Claude Desktop asks for confirmation before each use.

## Security

- The server requires a **Bearer token**. A request without it is refused (`Authorization data is wrong`); Claude Desktop sends it on every call.
- The token lives only in the local Claude Desktop config and in the n8n credential. It is **not** part of this repository.

## Testing

Checked manually through Claude Desktop:

| Check | Result |
|---|---|
| Lead count and hot-lead count match the sheet | Pass |
| Towns of the hot leads match the sheet | Pass |
| Follow-up message uses real lead data | Pass |
| Registering a complete lead writes a correct row, scored cold | Pass |
| Registering an incomplete lead ("Rui, Espinho") asks for the missing fields instead of inventing them | Pass |
| Request without token is refused | Pass |

## Limitations

- The `contacto` column holds a Telegram identifier, not a phone number or email, because the sheet comes from a Telegram-based agent. A real deployment would add a phone column.
- Authentication is a single shared token, enough for a demo. For several users, n8n's OAuth option would be the next step.
- The server is only reachable while n8n and the tunnel are running.

## Tech stack

n8n (self-hosted with Docker, exposed with ngrok) · n8n MCP Server Trigger · Google Sheets tools · Claude Desktop with `mcp-remote`

## Repository contents

| File | Description |
|---|---|
| `servidor-mcp-solnorte.json` | n8n workflow with the MCP server and its two tools |

## How to run

1. Run n8n with Docker and expose it over HTTPS (for example with ngrok), setting `WEBHOOK_URL` to the public address.
2. Create a Google Sheet with the columns `data, contacto, nome, localidade, tipo_imovel, fatura_mensal, prazo, horario_contacto, classificacao, resumo`.
3. Import the workflow, then create a Bearer Auth credential (token from `openssl rand -hex 32`) and a Google Sheets OAuth2 credential, and select your sheet in both tools.
4. Publish the workflow and copy the production MCP URL.
5. Add the server to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "solnorte": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://YOUR-DOMAIN/mcp/solnorte",
               "--header", "Authorization: Bearer ${AUTH_TOKEN}"],
      "env": { "AUTH_TOKEN": "your-token" }
    }
  }
}
```

6. Restart Claude Desktop and ask about your leads.

All data in this project is fictional.

---

Built by João as part of my AI Engineering portfolio.
