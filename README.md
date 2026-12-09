# IntelCue MCP Server

**Your AI marketing radar, inside Claude, ChatGPT and any MCP client: see what changed in your market and with competitors this week, and what to post next.**

[IntelCue](https://www.intelcue.ai) watches your market and competitors continuously and
turns what is happening into marketing opportunities. This repository documents the
**IntelCue MCP server**, which gives AI assistants read-only access to that intelligence
through the [Model Context Protocol](https://modelcontextprotocol.io), so you can ask
"What should we post this week?" or "What did our competitors change?" and get answers
from your own live data, not from general web knowledge.

It powers the **IntelCue Claude connector** (listed in
[Claude's Connectors Directory](https://claude.ai/directory/connectors/intelcue)), the
official **IntelCue ChatGPT app**, and any other AI assistant that supports remote MCP
servers.

## How it works

1. **You choose the sources** in IntelCue: newsletters, blogs, news keywords, YouTube
   channels, competitor websites, X accounts, Google Ads, patent filings, SEC filings and
   Certificate Transparency logs (new subdomains).
2. **IntelCue ingests them automatically** and analyzes them for trending topics,
   competitive moves and keywords.
3. **Your assistant reads the results** through this MCP server and drafts the LinkedIn
   post, newsletter section, blog outline or ad copy from the signal IntelCue found.

## Server details

- **Endpoint:** `https://api.intelcue.ai/v1/mcp`
- **Legacy endpoint:** `https://api.intelcue.ai/v1/mcp/sse`, used by the ChatGPT app
  and older setups. It runs the same server; the path ends in `/sse` for
  historical reasons.
- **Transport:** Streamable HTTP (official MCP SDK). The server does not use the legacy
  SSE transport on either path.
- **Auth:** OAuth 2.0 with dynamic client registration and PKCE. At sign-in you paste
  your IntelCue API key (`ic_sk_…`). Clients without OAuth can send the key as
  `Authorization: Bearer ic_sk_…` or in the `x-api-key` header.
- **Access:** read-only. Every response is scoped to your own workspace. Nothing is
  posted, changed or deleted on your behalf.
- **Plan:** the connection is part of IntelCue Pro.

**Get your API key** on the Connect page in your [IntelCue dashboard](https://www.intelcue.ai).

## Connect

### Claude: the IntelCue Claude connector

**From the Connectors Directory (recommended):**

1. Open the [IntelCue listing in Claude's Connectors Directory](https://claude.ai/directory/connectors/intelcue)
   and add it to Claude.
2. On the IntelCue sign-in page that opens, paste your API key and confirm.

**As a custom connector** (for example if you prefer to add it by hand):

1. In Claude, open **Customize → Connectors**, click **+**, then **Add custom connector**.
2. Name: `IntelCue`. URL: `https://api.intelcue.ai/v1/mcp`.
3. Click **Add**, then paste your API key on the IntelCue sign-in page.

Custom connectors are available on Claude's free and paid plans (free accounts can add
one); see Claude's
[custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### ChatGPT

IntelCue is an official ChatGPT app. In ChatGPT, search the Plugins directory for
**IntelCue** (or open the
[IntelCue app](https://chatgpt.com/plugins/plugin_asdk_app_6a6dc91907c08191b8634b76a0f844b1)),
click **+**, then **Sign in with IntelCue** and paste your API key.

### Any other MCP client

Point the client at `https://api.intelcue.ai/v1/mcp` over Streamable HTTP and either
complete the OAuth flow or send your key in the `x-api-key` header.

## Tools

All 7 tools are read-only (`readOnlyHint: true`), return structured output, and are
scoped to your workspace.

| Tool | What it returns |
|------|-----------------|
| `get_opportunities` | This week's ranked list of what to talk about: why it matters now, the supporting examples, and a ready-to-run prompt |
| `get_trending_topics` | Trending topics with a momentum level (Low to Very high), direction (rising, steady, cooling), mention counts and example articles |
| `get_competitive_insights` | Competitive alerts ranked by severity |
| `get_keywords` | Keywords and hashtags with volume and trend direction |
| `get_front_page_brief` | The latest weekly Front Page brief summarizing your market |
| `get_intel` | Recent items from every source you monitor in one call: newsletters, blogs, news, YouTube, website changes, patents (with patent numbers and companies), SEC filings, Google Ads (with a link to preview the ad), new subdomains and X posts. Filter by type, market or competitor, source, days or a search phrase; ask for full text to read whole newsletter issues and articles |
| `get_sources` | The sources you monitor, with type, market or competitor, status and last sync |

## Example prompts

- "What should we post this week? Draft a LinkedIn post for the top opportunity."
- "What are the top trending topics in my market right now?"
- "Any high-severity competitor moves in the last 7 days?"
- "Which keywords are surging, and which hashtags go with them?"
- "Summarize the latest newsletters and blog posts from my competitors."
- "Have any tracked companies filed patents recently?"
- "Pull my latest Front Page brief and turn it into a newsletter section."

## Privacy and data

- The server reads only data in your own IntelCue workspace: the sources you added and
  the analysis IntelCue produced from them.
- It does not read your conversations, chat history or files in Claude or ChatGPT. It
  receives only the tool call and its parameters.
- Your API key identifies your workspace. You can regenerate it at any time on the
  Connect page, which disconnects every client using the old key.
- Full details: [Privacy Policy](https://www.intelcue.ai/privacy-policy) and
  [Terms of Service](https://www.intelcue.ai/terms-of-service).

## Support

- Email: [contact@intelcue.ai](mailto:contact@intelcue.ai)
- Issues with this documentation: [open an issue](https://github.com/IntelCue/intelcue-mcp/issues)

## FAQ

**Do I need an IntelCue account?**
Yes. The server returns data from your IntelCue workspace, so you need an account and an
API key from the Connect page. The connection is part of IntelCue Pro.

**Can the assistant change anything in my account?**
No. Every tool is read-only.

**Which assistants are supported?**
Claude through the IntelCue Claude connector (claude.ai and Claude Desktop), ChatGPT
through the official IntelCue app, and any other client that supports remote MCP servers
over Streamable HTTP.

**Is my data shared with other users?**
No. Every tool call is scoped to your own workspace.

## Learn more

- **Product:** [www.intelcue.ai](https://www.intelcue.ai)
- **Competitive intelligence:** [intelcue.ai/solutions/competitive-intelligence](https://www.intelcue.ai/solutions/competitive-intelligence)
- **Personal branding:** [intelcue.ai/solutions/personal-branding](https://www.intelcue.ai/solutions/personal-branding)
- **Newsletter tracking:** [intelcue.ai/solutions/newsletter-tracker](https://www.intelcue.ai/solutions/newsletter-tracker)
- **Website change tracking:** [intelcue.ai/solutions/website-change-tracker](https://www.intelcue.ai/solutions/website-change-tracker)
- **Blog:** [intelcue.ai/blog](https://www.intelcue.ai/blog)

---

© IntelCue. Website: [https://www.intelcue.ai](https://www.intelcue.ai)
