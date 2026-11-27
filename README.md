# IntelCue MCP Server

**Your AI marketing radar, inside Claude, ChatGPT and any MCP client: see what changed in your market and with competitors this week, and what to post next.**

[IntelCue](https://www.intelcue.ai) watches your market and competitors continuously and
turns what is happening into marketing opportunities. This repository documents the
**IntelCue MCP server**, which gives AI assistants read-only access to that intelligence
through the [Model Context Protocol](https://modelcontextprotocol.io), so you can ask
"What should we post this week?" or "What did our competitors change?" and get answers
from your own live data, not from general web knowledge.

## How it works

1. **You choose the sources** in IntelCue: newsletters, blogs, news keywords, YouTube
   channels, competitor websites, X accounts, Google Ads, patent filings, SEC filings and
   Certificate Transparency logs (new subdomains).
2. **IntelCue ingests them automatically** and analyzes them for trending topics,
   competitive moves and keywords.
3. **Your assistant reads the results** through this MCP server and drafts the LinkedIn
   post, newsletter section, blog outline or ad copy from the signal IntelCue found.

## Server details

- **Endpoint:** `https://api.intelcue.ai/v1/mcp/sse`
- **Transport:** Streamable HTTP (official MCP SDK). The path ends in `/sse` for
  historical reasons; the server does not use the legacy SSE transport.
- **Auth:** OAuth 2.0 with dynamic client registration and PKCE. At sign-in you paste
  your IntelCue API key (`ic_sk_…`). Clients without OAuth can send the key as
  `Authorization: Bearer ic_sk_…` or in the `x-api-key` header.
- **Access:** read-only. Every response is scoped to your own workspace. Nothing is
  posted, changed or deleted on your behalf.

**Get your API key** on the Connect page in your [IntelCue dashboard](https://www.intelcue.ai).

## Connect

### Claude (claude.ai, Claude Desktop, Claude mobile)

**From the connectors directory:**

1. In Claude, open **Settings → Connectors** and browse the directory.
2. Search for **IntelCue** and click **Connect**.
3. On the IntelCue sign-in page, paste your API key and confirm.

**As a custom connector** (works on any paid Claude plan):

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `IntelCue`. URL: `https://api.intelcue.ai/v1/mcp/sse`.
3. Claude preselects SSE because the URL ends in `/sse`. Open **Advanced** and choose
   **Streamable HTTP**.
4. Click **Add**, then paste your API key on the IntelCue sign-in page.

### ChatGPT

IntelCue is an official ChatGPT app. In ChatGPT, search the Plugins directory for
**IntelCue**, click **+**, then **Sign in with IntelCue** and paste your API key.

### Claude Code

```bash
claude mcp add --transport http intelcue https://api.intelcue.ai/v1/mcp/sse
```

Then run `/mcp` in Claude Code and sign in with your API key.

### Smithery

Install from the [Smithery listing](https://smithery.ai) (`intelcue/intelcue`) and paste
your API key when prompted.

### Any other MCP client

Point the client at `https://api.intelcue.ai/v1/mcp/sse` over Streamable HTTP and either
complete the OAuth flow or send your key in the `x-api-key` header.

## Tools

All 9 tools are read-only (`readOnlyHint: true`), return structured output, and are
scoped to your workspace.

| Tool | What it returns |
|------|-----------------|
| `get_opportunities` | This week's ranked list of what to talk about: why it matters now, the supporting examples, and a ready-to-run prompt |
| `get_trending_topics` | Trending topics with momentum scores, change deltas, mention counts and example articles |
| `get_competitive_insights` | Competitive alerts ranked by severity |
| `get_keywords` | Keywords and hashtags with volume and trend direction |
| `get_front_page_brief` | The latest weekly Front Page brief summarizing your market |
| `get_newsletter_content` | Recent newsletter issues from your tracked newsletters |
| `get_blog_updates` | Recent posts from your monitored blogs and news feeds |
| `get_x_updates` | Recent posts from your tracked X accounts |
| `get_patent_filings` | Recent patent filings and grants from monitored companies |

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
API key from the Connect page.

**Can the assistant change anything in my account?**
No. Every tool is read-only.

**Which assistants are supported?**
Claude (web, Desktop, mobile and Claude Code), ChatGPT, and any client that supports
remote MCP servers over Streamable HTTP.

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
