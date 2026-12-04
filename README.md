# Brand Share Backlink Checker (MCP server)

A free SEO MCP server for anyone who swaps links with other websites. Connect
it to your AI assistant and ask in plain words. It reads the pages, finds the
links and tells you what to fix.

- **Server address:** `https://brandshare.io/mcp/`
- **Page and guide:** https://brandshare.io/mcp/
- **Price:** free. No account, no API key.
- **Works with:** Claude, ChatGPT, Claude Code, Cursor and any client that
  connects to a remote MCP server (Streamable HTTP).

This repository holds the server's description and its registry entry
(`server.json`). The server itself is hosted by [Brand Share](https://brandshare.io/).

## Tools

Both tools only read public web pages. They change nothing.

### Backlink Checker (`brandshare_check_backlinks`)

Give it the pages where partners promised to link to you. For each page it
reports:

- whether the link is live (a real link on the page, not one left in a
  comment or hidden from visitors);
- whether it points to the right address;
- whether search engines count it (no `nofollow`, `sponsored` or `ugc` mark,
  and the page is not set to `noindex`);
- whether your brand name is written correctly.

| Argument | Meaning |
|---|---|
| `your_url` | The address partners should link to |
| `brand_name` | Optional. The name exactly as it should be written |
| `pages` | 1 to 10 partner page addresses |
| `response_format` | `markdown` (default) or `json` |

### Reciprocal Link Checker (`brandshare_check_reciprocal_links`)

Give it your partners or resources page. It lists the websites you link to,
visits each one and looks for a link back to you. Every site is sorted: links
back, links back but needs attention, or no link back found on the pages read.

| Argument | Meaning |
|---|---|
| `your_pages` | 1 to 3 pages of your own site (a partners page, a resources page, the home page) |
| `brand_name` | Optional. The name exactly as it should be written |
| `limit` | Websites to check in this call, 1 to 10 (default 10) |
| `offset` | Websites to skip, to continue after an earlier call |
| `response_format` | `markdown` (default) or `json` |

Social networks and affiliate links are left out, and a referral link is
never opened, so no click is counted on your affiliate accounts.

## Connect it

**Claude:** open Connectors in your settings, choose Add custom connector and
paste the server address.

**ChatGPT:** on a paid plan, turn on Developer mode in the connector
settings, then add a custom MCP server with the server address.

**Claude Code:**

```bash
claude mcp add --transport http brandshare https://brandshare.io/mcp/
```

**Cursor and other MCP clients:** add the server to your MCP settings file.

```json
{
  "mcpServers": {
    "brandshare": {
      "url": "https://brandshare.io/mcp/"
    }
  }
}
```

Menu names change from version to version. In the settings of your assistant,
look for a custom connector or an MCP server.

## Try asking

- Check that these three partner pages link to https://example.com/ and spell
  our name "Example Coffee" correctly.
- Do the sites on our partners page, https://example.com/partners/, link back
  to us?
- Which of the links back to us are marked nofollow?

## What it does not do

- It checks the pages you name. It has no index of the web, so it cannot list
  every site that links to you.
- It reports no authority scores, traffic numbers or rankings.
- It reads each page as the server sends it. A link added later by JavaScript
  is not seen.
- On a partner site it reads a few likely pages, not the whole site, so a
  link deep in a blog can be missed.

## Limits and privacy

Fair use limits keep the server available for everyone: up to 10 pages or 10
websites per request. Reports go to your assistant and are not saved by Brand
Share. Details: https://brandshare.io/privacy-policy/#mcp

## Registry

Listed in the official MCP Registry as `io.brandshare/backlink-checker`.

## Contact

Questions or a problem to report: contact@brandshare.io

Brand Share helps businesses find related, non-competing partners to swap
links with: https://brandshare.io/
