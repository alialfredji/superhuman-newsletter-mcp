# superhuman-newsletter-mcp

An MCP server that fetches the full posts of two AI newsletters, [Superhuman AI](https://www.superhuman.ai) and [The Code](https://codenewsletter.ai), so Claude can write a digest from them.

- For people who read these newsletters and want a weekly summary from Claude.
- Claude gets the full text of each post, so there are no links to open.
- No API keys and no browser. It reads the public newsletter pages over plain HTTP.

## Quick start

Add it to Claude Desktop (`~/Library/Application Support/Claude/claude_desktop_config.json`) and restart the app:

```json
{
  "mcpServers": {
    "superhuman-newsletter": {
      "command": "npx",
      "args": ["superhuman-newsletter-mcp"]
    }
  }
}
```

Or run it from a checkout:

```bash
git clone https://github.com/alialfredji/superhuman-newsletter-mcp.git
cd superhuman-newsletter-mcp
npm install
npm run build
```

```json
{
  "mcpServers": {
    "superhuman-newsletter": {
      "command": "node",
      "args": ["/absolute/path/to/superhuman-newsletter-mcp/dist/index.js"]
    }
  }
}
```

Or connect to the hosted instance over HTTP, with nothing to install:

```json
{
  "mcpServers": {
    "superhuman-newsletter": {
      "url": "https://superhuman-newsletter-mcp.onrender.com/mcp"
    }
  }
}
```

## Usage

Two tools:

| Tool | Newsletter | `count` default | Range |
|------|------------|-----------------|-------|
| `fetch_superhuman_newsletters` | Superhuman AI | `7` | 1 to 30 |
| `fetch_code_newsletter` | The Code | `5` | 1 to 9 (the archive serves up to 9) |

Each returns one markdown document with every post's title, date, author, source URL, body, images and links.

Things to ask:

> "Fetch the last 7 Superhuman newsletters and write me a weekly digest"

> "Get the last 5 posts from The Code newsletter and summarize the key developer stories and tools"

> "Pull both newsletters and give me a combined weekly AI + dev digest with must-read links"

## How it works

1. Reads the newsletter homepage or archive to find post URLs.
2. Fetches each post, strips menus, ads and sponsor blocks, and turns the HTML into Markdown.
3. Pulls title, date, author and image from the page metadata.
4. Returns all posts as one markdown document.

## Docs

- [Deploy to Render](docs/deployment.md): run your own remote instance.
- [Development](docs/development.md): dev commands, project structure, tech stack.
