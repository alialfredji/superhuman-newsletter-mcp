# Deploy to Render

The repo ships with a `render.yaml` and `Dockerfile` — no configuration needed beyond connecting your GitHub account.

## Step 1 — Push to GitHub

Make sure your repo is pushed to GitHub (it already is at `github.com/alialfredji/superhuman-newsletter-mcp`). Render will pull from there.

## Step 2 — Create a Render account

Go to [render.com](https://render.com) and sign up or log in. The free plan is sufficient.

## Step 3 — Connect GitHub

In the Render dashboard, click your avatar (top right) → **Account Settings** → **Connected Accounts** → connect GitHub. Grant access to the `superhuman-newsletter-mcp` repo (or all repos).

## Step 4 — Deploy via Blueprint

1. In the Render dashboard click **New +** → **Blueprint**
2. Find and select the `superhuman-newsletter-mcp` repository
3. Render reads `render.yaml` automatically — you'll see a service named `superhuman-newsletter-mcp` listed
4. Click **Apply** — Render starts building the Docker image

The first build takes ~2–3 minutes (installing deps + compiling TypeScript). Subsequent deploys on every `git push` take ~1 minute.

## Step 5 — Confirm the service is live

Once the build finishes, Render assigns a URL like:
```
https://superhuman-newsletter-mcp.onrender.com
```

Verify it's running:
```bash
curl https://superhuman-newsletter-mcp.onrender.com/health
# → {"status":"ok"}
```

> **Note:** Free-tier services spin down after 15 minutes of inactivity. The first request after sleep takes ~30 seconds to wake up. Paid plans (`starter` and above) stay always-on.

## Step 6 — Connect Claude to the remote server

Add the deployed URL to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "superhuman-newsletter": {
      "url": "https://superhuman-newsletter-mcp.onrender.com/mcp"
    }
  }
}
```

Restart Claude Desktop — the tools are now available from any machine via the cloud.

## What gets deployed

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/mcp` | `POST` / `GET` / `DELETE` | MCP Streamable HTTP transport |
| `/health` | `GET` | Returns `{"status":"ok"}` for Render health checks |

## Updating the deployment

Every `git push` to `main` triggers an automatic redeploy on Render — no manual steps needed.
