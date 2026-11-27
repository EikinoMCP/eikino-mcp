# Eikino MCP server and agent skill

[Eikino](https://eikino.com) helps you find where a photo or video clip was filmed and inspect frames for AI generation signs (Sora, Veo, Kling, Runway, Seedance). This repository holds the connection details for its remote MCP server and a portable [Agent Skill](skills/eikino/SKILL.md) that teaches AI assistants to use it. Nothing needs to be installed locally.

- **MCP endpoint:** `https://eikino.com/mcp` (Streamable HTTP)
- **Auth:** `Authorization: Bearer <key>` (`ek_...`), created at [eikino.com/account/api](https://eikino.com/account/api). Listing tools works without a key; calling `locate_media` or `detect_ai_media` requires a key and shares your account checks.
- **Registry name:** `com.eikino/eikino` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.eikino/eikino)
- **Docs:** [eikino.com/docs/mcp](https://eikino.com/docs/mcp) · [REST API](https://eikino.com/docs/api) · [llms.txt](https://eikino.com/llms.txt)

## Pricing & privacy

- **Browser tools (free, no sign-in):** video to GIF, video to MP3, extract frames, EXIF viewer/stripper, remove audio, and client-side GPS/C2PA inspection run locally in your browser.
- **Web free tier:** 2 free AI location/detection checks per day and 2 free 3s 480p preset photo animations per day without an account.
- **API / MCP checks:** one-time credit packs with no subscription — **Starter** (`$4.90` for 25 checks) or **Plus** (`$9.90` for 80 checks), valid for 365 days (`1 check = 1 AI call`; `0 checks` if `locate_media` finds no reliable location; `get_credits` is free).
- **Privacy:** images and model answers from API/MCP calls are not stored.

## Connect

Set your key in `EIKINO_API_KEY`:

**Claude Code**

```bash
claude mcp add --transport http eikino https://eikino.com/mcp \
  --header "Authorization: Bearer $EIKINO_API_KEY"
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "eikino": {
      "type": "http",
      "url": "https://eikino.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:EIKINO_API_KEY}"
      }
    }
  }
}
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.eikino]
url = "https://eikino.com/mcp"
bearer_token_env_var = "EIKINO_API_KEY"
```

In Claude Desktop or ChatGPT, add `https://eikino.com/mcp` with your `Authorization: Bearer <key>` header.

## Tools

| Tool | Cost | What it does |
| --- | --- | --- |
| `locate_media` | 1 check (0 if unplaced) | Estimate where a photo or 1–4 video frames were filmed, returning place name, country, coordinates, confidence, uncertainty radius in km, visual clues and alternatives. |
| `detect_ai_media` | 1 check | Analyze 1–6 still frames (or a single image) for signs of AI generation vs. real camera footage, returning likelihood (`low`/`medium`/`high`), 0–100 score, summary, AI artifacts and real-footage signs. |
| `get_credits` | Free | Return available and held checks on the account. |

## REST API fallback

If your environment does not support MCP, use the REST endpoints with the same `Authorization: Bearer $EIKINO_API_KEY` header:

- `POST https://eikino.com/api/v1/locate`
- `POST https://eikino.com/api/v1/detect`
- `GET https://eikino.com/api/v1/credits`

## Agent Skill (`skills/eikino/SKILL.md`)

Install the portable skill from this repository:

```bash
npx skills add EikinoMCP/eikino-mcp
```

## Support

Questions or refunds (unused checks within 14 days): `support@eikino.com`.
