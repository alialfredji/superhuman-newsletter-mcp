# Development

```bash
# Install dependencies
npm install

# Run in dev mode — stdio (no build step)
npm run dev

# Run in dev mode — HTTP on port 3000
npm run dev:http

# Build
npm run build

# Run built server — stdio
npm start

# Run built server — HTTP
npm run start:http
```

HTTP mode auto-activates when the `PORT` environment variable is set (as Render does), or when the `--http` flag is passed.

### Project structure

```
src/
  index.ts        # All logic — scrapers, MCP tools, transport modes
Dockerfile        # Docker build for Render
render.yaml       # Render deployment config
tsconfig.json     # TypeScript config
```

### How it works

1. **Tool call received** — Claude requests N posts
2. **Listing scrape** — fetches the newsletter homepage/archive to collect post URLs
3. **Post scrape** — visits each URL, strips noise (nav, ads, sponsor blocks), converts HTML → Markdown via Turndown
4. **JSON-LD extraction** — pulls structured metadata (title, date, author, description, featured image) from each post
5. **Return** — single formatted markdown document handed back to Claude

Sponsor/ad sections (`PRESENTED BY`, `SPONSORED BY`) are automatically stripped. A 300ms polite delay is added between post fetches.

## Tech stack

- [`@modelcontextprotocol/sdk`](https://github.com/modelcontextprotocol/typescript-sdk) — MCP server + Streamable HTTP transport
- [`express`](https://expressjs.com) — HTTP server for remote mode
- [`node-html-parser`](https://github.com/taoqf/node-fast-html-parser) — HTML parsing
- [`turndown`](https://github.com/mixmark-io/turndown) — HTML → Markdown conversion
- [`zod`](https://zod.dev) — Input schema validation
