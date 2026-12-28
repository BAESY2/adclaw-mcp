# AdClaw

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-baesy2-adclaw-mcp-cfc8092f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-baesy2-adclaw-mcp-cfc8092f)

**Studio-grade ad creatives, campaign packs and commercial storyboards, generated inside Claude, ChatGPT and Cursor.**

AdClaw is a remote MCP server (Streamable HTTP). Connect it once, describe your product in chat, and get real, hosted product shots and ad visuals back as permanent image URLs. Prepaid credits, no subscription.

- Website and live generator: https://adclaw-mcp.sbae36175.workers.dev
- Remote MCP endpoint: `https://adclaw-mcp.sbae36175.workers.dev/mcp`
- Setup guide: https://adclaw-mcp.sbae36175.workers.dev/docs
- OpenAPI (ChatGPT Actions): https://adclaw-mcp.sbae36175.workers.dev/openapi.json
- MCP Registry: `io.github.BAESY2/adclaw-mcp`

## Showcase

Unretouched output from the live server.

| Cold brew can, studio | Perfume, cinematic 16:9 | Serum, editorial 4:5 |
| --- | --- | --- |
| ![Cold brew can, studio](https://adclaw-mcp.sbae36175.workers.dev/img/img_2y90eoTbSaPB7dWZC6.jpg) | ![Perfume, cinematic key visual](https://adclaw-mcp.sbae36175.workers.dev/img/img_ryP5JxArs2BkkKSXKS.jpg) | ![Serum, editorial](https://adclaw-mcp.sbae36175.workers.dev/img/img_xto5CxEiBMcJkd13jx.jpg) |

| Sneaker, bold 1:1 | Headphones, lifestyle 9:16 | Pour-over set, flat lay |
| --- | --- | --- |
| ![Sneaker, bold color](https://adclaw-mcp.sbae36175.workers.dev/img/img_C4026Lg1xGQhx8NeFH.jpg) | ![Headphones, story format](https://adclaw-mcp.sbae36175.workers.dev/img/img_TwjbirVsu3ZfY9EY9s.jpg) | ![Pour-over set, flat lay](https://adclaw-mcp.sbae36175.workers.dev/img/img_LPc1UznTbduukhp3B6.jpg) |

## Quickstart

1. Get a free key (10 credits, no card) at https://adclaw-mcp.sbae36175.workers.dev/#start, or:

   ```bash
   curl -X POST https://adclaw-mcp.sbae36175.workers.dev/api/keys \
     -H "Content-Type: application/json" -d '{}'
   ```

2. Add the remote MCP URL to your client (below), replacing `sk_live_YOUR_KEY` with your key.
3. Ask: *"Make a 16:9 hero shot for my cold brew can."*

Authentication: `Authorization: Bearer sk_live_...`, `X-API-Key`, or the `?key=` query parameter.

### Claude.ai / Claude Desktop

Settings → Connectors → **Add custom connector**, name it `AdClaw`, and paste:

```
https://adclaw-mcp.sbae36175.workers.dev/mcp?key=sk_live_YOUR_KEY
```

Leave the OAuth fields empty. Or use the Claude Desktop config file with the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "adclaw": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://adclaw-mcp.sbae36175.workers.dev/mcp?key=sk_live_YOUR_KEY"]
    }
  }
}
```

### ChatGPT

Settings → Apps & Connectors → Advanced settings → turn on **Developer mode** → **Create**, paste the MCP URL and set Authentication to **No authentication** (the key is in the URL):

```
https://adclaw-mcp.sbae36175.workers.dev/mcp?key=sk_live_YOUR_KEY
```

Custom GPT instead: Configure → Actions → import `https://adclaw-mcp.sbae36175.workers.dev/openapi.json`, Authentication: API Key, Bearer.

### Cursor

Add to `~/.cursor/mcp.json` (Cursor speaks Streamable HTTP natively):

```json
{
  "mcpServers": {
    "adclaw": {
      "url": "https://adclaw-mcp.sbae36175.workers.dev/mcp",
      "headers": { "Authorization": "Bearer sk_live_YOUR_KEY" }
    }
  }
}
```

### REST

```bash
curl https://adclaw-mcp.sbae36175.workers.dev/api/v1/creative \
  -H "Authorization: Bearer sk_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product":"amber glass serum bottle with a gold dropper","style":"editorial","format":"portrait"}'
```

## Tools

| Tool | Credits | What it does |
| --- | --- | --- |
| `generate_ad_creative` | 2 | One studio product shot or ad visual. Inputs: `product` (required), `style` (studio, editorial, lifestyle, flatlay, bold, cinematic), `format` (square 1:1, portrait 4:5, landscape 16:9, story 9:16), `scene`, `brand_colors`, `headline`, `seed`. Returns a permanent `image_url`; MCP clients also get the image inline. |
| `generate_ad_pack` | 5 | A 3-asset campaign pack: 16:9 hero, 1:1 feed and 9:16 story images, plus headlines, hooks, primary text and CTAs per placement. |
| `generate_storyboard` | 1 | A shot-by-shot 15s or 30s commercial: timing, camera, action, voiceover, on-screen text and a text-to-video prompt per shot. |
| `check_credits` | free | Remaining credits, plan and recent image URLs. |

Errors: `401` missing/invalid key, `402` not enough credits, `429` rate limited, `502` model error (credits refunded automatically).

## Pricing

One-time credit packs. Credits never expire.

| Pack | Price | Credits |
| --- | --- | --- |
| Free key | $0 | 10 |
| Starter | $19 | 100 |
| Studio | $49 | 350 |
| Agency | $99 | 900 |

Top up at https://adclaw-mcp.sbae36175.workers.dev/account (USDC on Base, credited automatically after on-chain verification).

## Protocol

Streamable HTTP, JSON-RPC 2.0. Protocol versions: 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05.

- MCP card: https://adclaw-mcp.sbae36175.workers.dev/.well-known/mcp.json
- llms.txt: https://adclaw-mcp.sbae36175.workers.dev/llms.txt
- Registry metadata: [`server.json`](server.json)
- OpenAPI 3.1: [`openapi.json`](openapi.json)

## License

[MIT](LICENSE). The hosted service itself is operated by Autolinkfa (오토링크).
