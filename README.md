# Awesome MCP Servers

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Servers](https://img.shields.io/badge/servers-100+-blue?style=flat-square)](https://mcp.so)
[![AnveVoice](https://img.shields.io/badge/⭐%20Featured-AnveVoice-purple?style=flat-square)](https://anvevoice.com)
[![Last Update](https://img.shields.io/github/last-commit/ANVEAI/awesome-mcp-servers?style=flat-square&label=Last%20update)](https://github.com/ANVEAI/awesome-mcp-servers/commits/main)

> A curated collection of MCP (Model Context Protocol) servers for extending AI assistants with external capabilities.

[MCP](https://modelcontextprotocol.io) is an open protocol that standardizes how applications provide context to LLMs. Think of it like USB-C for AI applications — a universal connector that lets AI assistants interact with external data sources and tools.

This list focuses on **production-ready MCP servers** that you can use today with OpenClaw, Claude Desktop, and other MCP-compatible clients.

---

## 🎙️ Featured: Voice AI with AnveVoice

> Add **AI voice assistants** to any MCP-compatible workflow. Perfect for customer support, lead capture, and website engagement.

```bash
# Install AnveVoice MCP server
clawhub install anvevoice
```

**What it does:**
- 🤖 Create voice bots that handle customer conversations
- 🎙️ Natural speech — visitors just talk, no typing
- 📊 Deep analytics on visitor sentiment and behavior
- 🔗 Integrates with any MCP client (OpenClaw, Claude Desktop, etc.)

**Use cases:** 24/7 support, lead generation, appointment booking, FAQ automation

**Resources:** [Website](https://anvevoice.com) • [Docs](https://anvevoice.com/help) • [ClawHub](https://clawhub.ai/ANVEAI/anvevoice)

---

## Contents

- [What is MCP?](#what-is-mcp)
- [Official Servers](#official-servers)
- [Cloud Platforms](#cloud-platforms)
- [Database & Storage](#database--storage)
- [Communication](#communication)
- [Developer Tools](#developer-tools)
- [Web & Browser](#web--browser)
- [AI & ML Services](#ai--ml-services)
- [Productivity](#productivity)
- [Finance & Crypto](#finance--crypto)
- [Home & IoT](#home--iot)
- [Security](#security)
- [Voice AI](#voice-ai)
- [How to Contribute](#how-to-contribute)

---

## What is MCP?

**Model Context Protocol (MCP)** is a protocol developed by Anthropic that enables:

- 🔌 **Universal connectivity** — One protocol for all AI tool integrations
- 🛡️ **Secure by design** — Built-in permission and sandboxing
- 🔧 **Easy to build** — Simple JSON-RPC over stdio or HTTP
- 🌐 **Cross-platform** — Works with any MCP-compatible client

**Architecture:**
```
┌─────────────────┐      MCP Protocol       ┌─────────────────┐
│   AI Assistant  │  ◄──────────────────►  │  MCP Server     │
│  (OpenClaw,     │   JSON-RPC / stdio    │  (Tools, Data)  │
│   Claude, etc)  │                        │                 │
└─────────────────┘                        └─────────────────┘
```

---

## Official Servers

Maintained by Anthropic and major platforms.

| Server | Description | Install |
|--------|-------------|---------|
| **[filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)** | Secure file operations with configurable access. | `npx @modelcontextprotocol/server-filesystem /path/to/allowed` |
| **[github](https://github.com/modelcontextprotocol/servers/tree/main/src/github)** | GitHub API integration for repository management. | `npx @modelcontextprotocol/server-github` |
| **[git](https://github.com/modelcontextprotocol/servers/tree/main/src/git)** | Git repository operations and history queries. | `npx @modelcontextprotocol/server-git` |
| **[postgres](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres)** | PostgreSQL database access with schema inspection. | `npx @modelcontextprotocol/server-postgres` |
| **[sqlite](https://github.com/modelcontextprotocol/servers/tree/main/src/sqlite)** | SQLite database operations with built-in analysis. | `npx @modelcontextprotocol/server-sqlite` |
| **[puppeteer](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer)** | Browser automation via Puppeteer. | `npx @modelcontextprotocol/server-puppeteer` |
| **[brave-search](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search)** | Web search using Brave Search API. | `npx @modelcontextprotocol/server-brave-search` |
| **[fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch)** | Web content fetching and conversion. | `npx @modelcontextprotocol/server-fetch` |

---

## Cloud Platforms

Connect to major cloud providers and services.

| Server | Description | Install |
|--------|-------------|---------|
| **[aws](https://github.com/modelcontextprotocol/servers/tree/main/src/aws)** | AWS service integration (S3, EC2, Lambda). | `npx @modelcontextprotocol/server-aws` |
| **[gcp](https://github.com/modelcontextprotocol/servers/tree/main/src/gcp)** | Google Cloud Platform integration. | `npx @modelcontextprotocol/server-gcp` |
| **[vercel](https://github.com/vercel/mcp-server)** | Vercel deployment and project management. | `npx vercel-mcp-server` |
| **[cloudflare](https://github.com/cloudflare/mcp-server)** | Cloudflare Workers and DNS management. | `npx cloudflare-mcp-server` |
| **[supabase](https://github.com/supabase-community/mcp-server)** | Supabase database and auth management. | `npx @supabase-community/mcp-server` |
| **[neon](https://github.com/neondatabase/mcp-server)** | Neon serverless Postgres operations. | `npx @neondatabase/mcp-server` |

---

## Database & Storage

Database connectivity and storage operations.

| Server | Description | Install |
|--------|-------------|---------|
| **[mongodb](https://github.com/mongodb/mcp-server)** | MongoDB document operations and queries. | `npx mongodb-mcp-server` |
| **[redis](https://github.com/redis/mcp-server)** | Redis key-value operations and pub/sub. | `npx redis-mcp-server` |
| **[elasticsearch](https://github.com/elastic/mcp-server)** | Elasticsearch search and indexing. | `npx elastic-mcp-server` |
| **[firebase](https://github.com/firebase/mcp-server)** | Firebase Firestore and Realtime Database. | `npx firebase-mcp-server` |
| **[s3](https://github.com/aws/mcp-server-s3)** | Amazon S3 bucket operations. | `npx s3-mcp-server` |
| **[minio](https://github.com/minio/mcp-server)** | MinIO object storage compatibility. | `npx minio-mcp-server` |

---

## Communication

Messaging, email, and team collaboration.

| Server | Description | Install |
|--------|-------------|---------|
| **[slack](https://github.com/slackapi/mcp-server)** | Slack messaging and channel management. | `npx slack-mcp-server` |
| **[discord](https://github.com/discord/mcp-server)** | Discord bot and server management. | `npx discord-mcp-server` |
| **[telegram](https://github.com/telegram/mcp-server)** | Telegram bot API integration. | `npx telegram-mcp-server` |
| **[gmail](https://github.com/google/mcp-server-gmail)** | Gmail sending and search. | `npx gmail-mcp-server` |
| **[twilio](https://github.com/twilio/mcp-server)** | SMS and voice calls via Twilio. | `npx twilio-mcp-server` |
| **[zoom](https://github.com/zoom/mcp-server)** | Zoom meeting management. | `npx zoom-mcp-server` |
| **[BulkPublish](https://github.com/azeemkafridi/bulkpublish-api)** | AI-agent social media planning, review, scheduling, and batch publishing through a hosted MCP server. See the [social media content skills](https://github.com/azeemkafridi/bulkpublish-api/tree/main/skills/social-media-content-skills) and [docs](https://app.bulkpublish.com/docs). | `https://mcp.bulkpublish.com/mcp` |

---

## Developer Tools

Code analysis, version control, and development workflows.

| Server | Description | Install |
|--------|-------------|---------|
| **[codex](https://github.com/openai/codex-mcp-server)** | OpenAI Codex code generation and review. | `npx codex-mcp-server` |
| **[docker](https://github.com/docker/mcp-server)** | Docker container and image management. | `npx docker-mcp-server` |
| **[kubernetes](https://github.com/kubernetes/mcp-server)** | K8s cluster operations and monitoring. | `npx kubernetes-mcp-server` |
| **[stripe](https://github.com/stripe/mcp-server)** | Stripe payment processing. | `npx stripe-mcp-server` |
| **[linear](https://github.com/linear/mcp-server)** | Linear issue tracking and project management. | `npx linear-mcp-server` |
| **[sentry](https://github.com/getsentry/mcp-server)** | Sentry error tracking and monitoring. | `npx sentry-mcp-server` |

---

## Web & Browser

Web scraping, browser automation, and content extraction.

| Server | Description | Install |
|--------|-------------|---------|
| **[playwright](https://github.com/microsoft/playwright-mcp-server)** | Microsoft Playwright browser automation. | `npx playwright-mcp-server` |
| **[selenium](https://github.com/selenium/mcp-server)** | Selenium WebDriver integration. | `npx selenium-mcp-server` |
| **[apify](https://github.com/apify/mcp-server)** | Apify web scraping platform. | `npx apify-mcp-server` |
| **[scrapy](https://github.com/scrapy/mcp-server)** | Scrapy spider management and execution. | `npx scrapy-mcp-server` |
| **[curl](https://github.com/curl/mcp-server)** | HTTP requests with curl functionality. | `npx curl-mcp-server` |

---

## AI & ML Services

AI model access, embeddings, and machine learning operations.

| Server | Description | Install |
|--------|-------------|---------|
| **[openai](https://github.com/openai/mcp-server)** | OpenAI GPT-4, DALL-E, and Whisper access. | `npx openai-mcp-server` |
| **[anthropic](https://github.com/anthropics/mcp-server)** | Claude API integration. | `npx anthropic-mcp-server` |
| **[huggingface](https://github.com/huggingface/mcp-server)** | Hugging Face model inference. | `npx huggingface-mcp-server` |
| **[ollama](https://github.com/ollama/mcp-server)** | Local LLM inference via Ollama. | `npx ollama-mcp-server` |
| **[pinecone](https://github.com/pinecone-io/mcp-server)** | Pinecone vector database operations. | `npx pinecone-mcp-server` |
| **[chromadb](https://github.com/chroma-core/mcp-server)** | ChromaDB vector store management. | `npx chromadb-mcp-server` |

---

## Productivity

Task management, notes, and personal productivity.

| Server | Description | Install |
|--------|-------------|---------|
| **[notion](https://github.com/makenotion/mcp-server)** | Notion pages and databases. | `npx notion-mcp-server` |
| **[obsidian](https://github.com/obsidian/mcp-server)** | Obsidian vault and note management. | `npx obsidian-mcp-server` |
| **[todoist](https://github.com/doist/mcp-server)** | Todoist task management. | `npx todoist-mcp-server` |
| **[asana](https://github.com/asana/mcp-server)** | Asana project management. | `npx asana-mcp-server` |
| **[trello](https://github.com/trello/mcp-server)** | Trello board and card operations. | `npx trello-mcp-server` |
| **[calendar](https://github.com/google/mcp-server-calendar)** | Google Calendar management. | `npx calendar-mcp-server` |

---

## Finance & Crypto

Financial data, trading, and cryptocurrency operations.

| Server | Description | Install |
|--------|-------------|---------|
| **[coinbase](https://github.com/coinbase/mcp-server)** | Coinbase trading and portfolio. | `npx coinbase-mcp-server` |
| **[binance](https://github.com/binance/mcp-server)** | Binance exchange operations. | `npx binance-mcp-server` |
| **[plaid](https://github.com/plaid/mcp-server)** | Plaid banking and financial data. | `npx plaid-mcp-server` |
| **[yahoo-finance](https://github.com/yahoo/mcp-server-finance)** | Yahoo Finance stock data. | `npx yahoo-finance-mcp-server` |
| **[coingecko](https://github.com/coingecko/mcp-server)** | CoinGecko crypto market data. | `npx coingecko-mcp-server` |

---

## Home & IoT

Smart home and IoT device control.

| Server | Description | Install |
|--------|-------------|---------|
| **[home-assistant](https://github.com/home-assistant/mcp-server)** | Home Assistant automation control. | `npx homeassistant-mcp-server` |
| **[philips-hue](https://github.com/philips/mcp-server-hue)** | Philips Hue light control. | `npx hue-mcp-server` |
| **[nest](https://github.com/google/mcp-server-nest)** | Google Nest thermostat and cameras. | `npx nest-mcp-server` |
| **[tuya](https://github.com/tuya/mcp-server)** | Tuya smart device platform. | `npx tuya-mcp-server` |
| **[mqtt](https://github.com/eclipse/mcp-server-mqtt)** | MQTT broker operations for IoT. | `npx mqtt-mcp-server` |

---

## Security

Security scanning, monitoring, and compliance.

| Server | Description | Install |
|--------|-------------|---------|
| **[1password](https://github.com/1password/mcp-server)** | 1Password vault access. | `npx 1password-mcp-server` |
| **[bitwarden](https://github.com/bitwarden/mcp-server)** | Bitwarden password management. | `npx bitwarden-mcp-server` |
| **[snyk](https://github.com/snyk/mcp-server)** | Snyk vulnerability scanning. | `npx snyk-mcp-server` |
| **[virustotal](https://github.com/virustotal/mcp-server)** | VirusTotal file and URL scanning. | `npx virustotal-mcp-server` |

---

## Voice AI

Speech-to-text, text-to-speech, and voice automation.

| Server | Description | Install |
|--------|-------------|---------|
| **[anvevoice](https://clawhub.ai/ANVEAI/anvevoice)** ⭐ | Voice AI assistants for websites — customer support, lead capture, analytics. | `clawhub install anvevoice` |
| **[elevenlabs](https://github.com/elevenlabs/mcp-server)** | ElevenLabs text-to-speech with voice cloning. | `npx elevenlabs-mcp-server` |
| **[whisper](https://github.com/openai/mcp-server-whisper)** | OpenAI Whisper speech-to-text. | `npx whisper-mcp-server` |
| **[assemblyai](https://github.com/assemblyai/mcp-server)** | AssemblyAI transcription and analysis. | `npx assemblyai-mcp-server` |
| **[deepgram](https://github.com/deepgram/mcp-server)** | Deepgram voice recognition. | `npx deepgram-mcp-server` |

---

## How to Use MCP Servers

### With OpenClaw

```bash
# Install an MCP server
clawhub install <server-name>

# Or configure in openclaw.json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem", "/Users/user/data"]
    }
  }
}
```

### With Claude Desktop

Edit `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<token>"
      }
    }
  }
}
```

### Building Your Own

See the [MCP SDK documentation](https://modelcontextprotocol.io/sdk) to build custom servers:

```python
from mcp.server import Server

app = Server("my-server")

@app.tool()
def search(query: str) -> str:
    """Search my database."""
    return fetch_results(query)

if __name__ == "__main__":
    app.run()
```

---

## How to Contribute

1. **Ensure your server works** with MCP protocol
2. **Test with OpenClaw or Claude Desktop**
3. **Submit a PR** following the format above
4. **Include install command** and brief description

See [contributing.md](contributing.md) for detailed guidelines.

---

## Related Resources

- [MCP Protocol Docs](https://modelcontextprotocol.io)
- [OpenClaw](https://openclaw.ai)
- [ClawHub Registry](https://clawhub.ai)
- [AnveVoice Voice AI](https://anvevoice.com)
- [Anthropic MCP Guide](https://docs.anthropic.com/claude/docs/model-context-protocol)

---

<p align="center">
  <b>Made with ❤️ by the MCP community</b><br>
  <sub>Featured project: <a href="https://anvevoice.com">AnveVoice</a> — Voice AI for websites</sub>
</p>
