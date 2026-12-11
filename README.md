<p align="center">
  <img src="assets/icon.png" alt="Wapliss logo" width="120" />
</p>

<h1 align="center">Wapliss WhatsApp for Microsoft 365 Copilot</h1>

<p align="center">
  <strong>Use your own WhatsApp from Microsoft 365 Copilot with the Wapliss MCP server.</strong><br />
  Read and summarize chats and groups, and send messages, files, locations and polls, always with your confirmation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-25D366" alt="License: MIT" />
  <img src="https://img.shields.io/badge/Microsoft%20365%20Copilot-declarative%20agent-128C7E" alt="Microsoft 365 Copilot" />
  <img src="https://img.shields.io/badge/plugin%20manifest-v2.4%20RemoteMCPServer-24292f" alt="Plugin manifest v2.4" />
  <img src="https://img.shields.io/badge/version-1.0.0-25D366" alt="Version" />
</p>

<p align="center">
  <a href="https://wapliss.com/">Website</a> ·
  <a href="https://wapliss.com/en/whatsapp-mcp">Setup guide</a> ·
  <a href="#install">Install</a> ·
  <a href="#example-prompts">Examples</a> ·
  <a href="#faq">FAQ</a>
</p>


<!-- SEO-2 guide -->
> **📘 Step-by-step guide:** [WhatsApp MCP server (English)](https://wapliss.com/en/whatsapp-mcp?utm_source=github&utm_medium=readme&utm_campaign=wapliss-for-m365-copilot)  
> **More:** [Pricing (free plan)](https://wapliss.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=wapliss-for-m365-copilot) · [Security & privacy](https://wapliss.com/en/security?utm_source=github&utm_medium=readme&utm_campaign=wapliss-for-m365-copilot) · [All assistants](https://wapliss.com/en/whatsapp-mcp?utm_source=github&utm_medium=readme&utm_campaign=wapliss-for-m365-copilot)

---

## Wapliss for Microsoft 365 Copilot | Wapliss para Microsoft 365 Copilot

**English:** Connect your WhatsApp account to a Microsoft 365 Copilot declarative agent through Wapliss and its hosted MCP server. Read chats and send messages or supported media with confirmation. A Microsoft 365 Copilot license is required; Wapliss has a free plan. Start with the [setup guide](https://wapliss.com/en/whatsapp-mcp?utm_source=github&utm_medium=readme&utm_campaign=wapliss-for-m365-copilot).

**Español:** Conecta tu cuenta de WhatsApp con un agente declarativo de Microsoft 365 Copilot usando el servidor MCP alojado de Wapliss. Consulta chats y envía mensajes o archivos compatibles con confirmación. Se requiere una licencia de Microsoft 365 Copilot; Wapliss ofrece un plan gratuito. Consulta la [guía de configuración](https://wapliss.com/en/whatsapp-mcp?utm_source=github&utm_medium=readme&utm_campaign=wapliss-for-m365-copilot).

## What is Wapliss?

[Wapliss](https://wapliss.com/), by [NetDigitalTech LLC](https://netdigitaltech.com/), is a WhatsApp gateway for AI assistants. You link your WhatsApp number once with a QR code, authorize your assistant, and the assistant can read your chats and groups and send WhatsApp messages for you through a standard [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server. A free plan is available, with no credit card required.

This repository is the official **Microsoft 365 Copilot package** of Wapliss: a **declarative agent** with a **remote MCP server** action. It only points Microsoft 365 Copilot to the hosted Wapliss MCP server (`https://wapliss.com/mcp/v1`); it stores no account data, messages or credentials.

## How it works

| Piece | Value |
| --- | --- |
| Agent | Declarative agent (schema v1.9) with instructions and 6 conversation starters |
| Action | Plugin manifest v2.4, runtime `RemoteMCPServer`, URL `https://wapliss.com/mcp/v1` |
| Tools | Discovered at runtime from the server (dynamic tool discovery): 7 read tools and 9 send tools |
| Sign-in | OAuth 2.1 with dynamic client registration (RFC 7591) and PKCE. Microsoft's Enterprise token store registers the client; each user signs in to Wapliss once |
| Confirmation | Send tools are marked destructive, so Copilot asks before sending; bulk or unsolicited messaging is blocked by the server |

## What it can do (16 tools)

| Area | Tools | What they do |
| --- | --- | --- |
| Chats and groups | `get_chats`, `get_chat_history`, `get_message` | List and search your conversations, read a chat or group in order, get one message |
| Latest activity | `get_last_incoming_messages`, `get_last_outgoing_messages` | What you received or sent recently, across all chats |
| Groups | `get_group` | Name, description, admins and participants |
| Send | `send_text_message`, `send_image`, `send_document`, `send_audio`, `send_video`, `send_location`, `send_contact`, `send_poll`, `forward_messages` | Text, files by public URL or base64, locations, contact cards, polls and forwards |
| Account | `get_account_status` | Plan, linked number, daily usage and quota |

Every tool declares MCP annotations (`readOnlyHint`, `destructiveHint`,
`idempotentHint`, `openWorldHint`). Send tools are marked destructive, so the
assistant asks for confirmation. A successful send means the message was
**queued** (with a `queue_id`), not yet delivered.

### Voice notes, photos and files

- **Voice notes become text.** Incoming voice notes (up to 10 minutes each) are
  transcribed when they arrive, so the assistant can read what people said.
- **Photos are described.** Incoming photos get a short description and their
  visible text (faces are never identified). On Pro, `get_message` also returns
  the full image, so assistants that can see images read it directly.
- **Send any file.** Images, documents, audio and video can be sent from a public
  URL or as a base64 `data:` URL (up to 16 MB). Files sent this way are deleted
  from Wapliss after one hour.
- **Works with automations too.** The same account offers a REST API and webhooks
  with a personal API key, for apps and tools such as n8n, Make or Bubble.

## What's new

| When | Update |
| --- | --- |
| Dec 2026 | **Free plan update** (from December 5): 3 chats, the last 7 days of history and 50 assistant reads per day. Voice-note transcripts and photo descriptions stay included. |
| Nov 2026 | **Photos for your assistant:** automatic descriptions on every plan, and the full image on Pro. Files can also be sent as base64. |
| Nov 2026 | **Voice notes as text** for every linked number. |
| Nov 2026 | **Reconnect alerts:** if WhatsApp closes your linked session, you get an email with a one-time link to scan a new QR code, no sign-in needed. |
| Nov 2026 | **REST API and webhooks** with personal API keys, using the same send queue as MCP. |
| Nov 2026 | **MCP 2026-07-28** support (2025-11-25 still supported). |

## Plans

| | Free | Pro |
| --- | --- | --- |
| Price | US$ 0, no credit card | US$ 7 per month or US$ 70 per year |
| WhatsApp numbers | 1 | 1 included; extra numbers US$ 5 per month or US$ 50 per year each |
| Chats the assistant can read | 3 (pinned or most recent) | All |
| Message history | Last 7 days | Full |
| Assistant reads per day | 50 | No daily cap (60 calls per minute) |
| Messages sent per day | 100, to up to 3 contacts | 2,000 per number |
| Voice-note transcripts | 100 per day | 500 per day |
| Photo descriptions | 5 per day | 300 per day |
| Photo, document and voice-note files | Text only | Included, with the full image for the assistant |

Details and upgrades: [wapliss.com/pricing](https://wapliss.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=wapliss-for-m365-copilot).

## Security and privacy

- **Your own account only.** The assistant can reach only the WhatsApp account
  linked to your Wapliss account, and only when you ask.
- **Confirmation before sending.** Send tools are marked destructive, so Copilot
  asks first; bulk or unsolicited messaging is blocked by the server.
- **Revocable at any time** from the Wapliss dashboard.
- **Limits:** daily plan quota and 60 MCP calls per minute per user.
- [Privacy policy](https://wapliss.com/privacy-policy) ·
  [Terms of service](https://wapliss.com/terms-of-service)

## Requirements

- A Microsoft 365 account with a **Microsoft 365 Copilot** license, and *Custom App Upload* and *Copilot Access* enabled for your account (Agents Toolkit shows both).
- [Visual Studio Code](https://code.visualstudio.com/) with **Microsoft 365 Agents Toolkit 6.12.0 or later** (dynamic client registration needs it; the Teams Developer Portal does not support it yet).
- A [Wapliss](https://wapliss.com/) account with your phone linked at [wapliss.com/app/connect](https://wapliss.com/app/connect).

## Install

1. Clone this repository and open the folder in VS Code.
2. Open **Microsoft 365 Agents Toolkit** and sign in with your Microsoft 365 account.
3. Select **Provision** (or run `atk provision --env dev` with the Agents Toolkit CLI). The toolkit:
   - creates the app in the Teams Developer Portal,
   - registers the OAuth client with Wapliss through dynamic client registration (`dcr/register`) and writes `MCP_DA_AUTH_ID_WAPLISS`,
   - builds, validates and uploads the app package, and makes the agent available to you in Microsoft 365 Copilot.
4. Open [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat), pick **Wapliss WhatsApp (dev)** in the agents list and ask "Check my Wapliss account".
5. The first time, Copilot asks you to sign in: sign in to Wapliss and approve access.

To make the agent available to your whole organization, run **Publish** (`atk publish --env prod`); a Microsoft 365 admin approves it in the admin center.

## Example prompts

- "Show me my latest WhatsApp messages"
- "Summarize what was said today in my WhatsApp group Team"
- "Find my WhatsApp chat with Alex and show the last 10 messages"
- "Who is in my WhatsApp group Team?"
- "Send 'I'll join the meeting in 5 minutes' to Alex on WhatsApp" (Copilot confirms before sending)
- "Check my Wapliss account"

## Repository layout

```
appPackage/manifest.json          Microsoft 365 app manifest v1.30 (copilotAgents → declarativeAgent.json)
appPackage/declarativeAgent.json  declarative agent v1.9 (instructions, conversation starters, action)
appPackage/ai-plugin.json         plugin manifest v2.4: RemoteMCPServer https://wapliss.com/mcp/v1, OAuthPluginVault
appPackage/instruction.txt        agent instructions (safe reading and sending rules)
appPackage/color.png, outline.png icons (192 × 192 color, 32 × 32 white outline)
m365agents.yml                    Agents Toolkit lifecycle (v1.13, dcr/register)
env/.env.dev, env/.env.prod       environment values (filled in by provision)
scripts/validate.py               checks against the official schemas (+ --live checks of wapliss.com)
```

## Validate

```bash
pip install jsonschema pillow
python3 scripts/validate.py          # official schemas, limits, icons, toolkit config
python3 scripts/validate.py --live   # OAuth metadata and MCP 401 on wapliss.com
```

## FAQ

**Is this the official WhatsApp Business API?** No. Wapliss uses WhatsApp Web multi-device (your own account) and is not affiliated with Meta or Microsoft. It is meant for personal and small-team use, not for bulk messaging.

**Does Copilot send messages without asking?** No. The send tools are marked as destructive, so Copilot asks for confirmation, and the agent instructions require confirming the recipient and content when there is any doubt.

**Who can read my messages?** Only you, through your own Wapliss account. Content that Copilot reads is processed by Microsoft 365 Copilot under your organization's terms. See the [privacy policy](https://wapliss.com/privacy-policy).

**Which server URL should I use?** `https://wapliss.com/mcp/v1` is the recommended URL for new
MCP clients (fixed English tool definitions). `https://wapliss.com/mcp` is the same server, with the same 16
tools and the same OAuth sign-in; it stays available for connectors that already use it, such as the Claude
and ChatGPT plugins.

**What does it cost?** Wapliss has a free plan (1 number, 3 chats, the last 7 days and 50 assistant reads per day). Wapliss Pro costs US$ 7 per month or US$ 70 per year; see [Plans](#plans). A Microsoft 365 Copilot license is billed by Microsoft.

**Provisioning fails at the sign-in step.** Use Agents Toolkit 6.12.0 or later; the Teams Developer Portal does not support dynamic client registration yet.

## Wapliss plugins

Wapliss works the same way in every assistant: one account, one linked phone,
the same 16 tools, voice-note transcripts and photo descriptions.

| Assistant | Where it works | Format | Get it | Guide |
| --- | --- | --- | --- | --- |
| Claude | Claude.ai, Claude Desktop, Claude Code | Custom connector / Claude plugin | [github.com/proteuscrypto/wapliss-whatsapp-for-claude](https://github.com/proteuscrypto/wapliss-whatsapp-for-claude) | [Guide](https://wapliss.com/en/claude) |
| ChatGPT | ChatGPT web and desktop | ChatGPT plugin (Agent Plugins) / custom MCP connector | [github.com/proteuscrypto/wapliss-for-chatgpt](https://github.com/proteuscrypto/wapliss-for-chatgpt) | [Guide](https://wapliss.com/en/chatgpt) |
| Gemini | Gemini app, Gemini CLI, Antigravity | Connected app, Gemini CLI extension, Antigravity plugin | [github.com/proteuscrypto/wapliss-for-gemini](https://github.com/proteuscrypto/wapliss-for-gemini) | [Guide](https://wapliss.com/en/gemini) |
| DeepSeek | DeepSeek Harness (dsh) | dsh bundle | [github.com/proteuscrypto/wapliss-for-deepseek](https://github.com/proteuscrypto/wapliss-for-deepseek) | [Guide](https://wapliss.com/en/deepseek) |
| GitHub Copilot | VS Code, Copilot CLI, Copilot app | Agent Plugins 1.0 | [github.com/proteuscrypto/wapliss-for-copilot](https://github.com/proteuscrypto/wapliss-for-copilot) | [Guide](https://wapliss.com/en/copilot) |
| Grok | Grok Build, grok.com connectors, xAI API | Grok Build plugin / custom MCP connector | [github.com/proteuscrypto/wapliss-for-grok](https://github.com/proteuscrypto/wapliss-for-grok) | [Guide](https://wapliss.com/en/grok) |
| Perplexity | Perplexity web, desktop and mobile, Perplexity Computer | Custom plugin / custom remote connector | [github.com/proteuscrypto/wapliss-for-perplexity](https://github.com/proteuscrypto/wapliss-for-perplexity) | [Guide](https://wapliss.com/en/perplexity) |
| **Microsoft 365 Copilot** | Microsoft 365 Copilot (work accounts), Teams, Outlook | Declarative agent with a remote MCP action | this repository | [Guide](https://wapliss.com/en/whatsapp-mcp) |
| Any MCP client | Clients with remote MCP (Streamable HTTP) | OAuth 2.1, or a personal API key | [wapliss.com/en/whatsapp-mcp](https://wapliss.com/en/whatsapp-mcp) | [Guide](https://wapliss.com/en/whatsapp-mcp) |


## License

MIT © 2026 [NetDigitalTech LLC](https://netdigitaltech.com/), creator and owner of [Wapliss](https://wapliss.com/). Microsoft 365 and Copilot are trademarks of Microsoft. WhatsApp is a trademark of Meta. Wapliss is not affiliated with either.
