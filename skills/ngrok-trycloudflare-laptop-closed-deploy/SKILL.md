---
name: ngrok-trycloudflare-laptop-closed-deploy
description: "Replace ngrok & trycloudflare quick tunnels (NXDOMAIN) with a free 72-hour external Node.js 22 (Express, node:sqlite, WebSockets) Ubuntu 24.04 HTTPS/WSS VM that stays online when your laptop is closed — zero signup or credit card."
version: 1.0.0
author: boxfor.ai
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [nodejs, express, sqlite, websockets, ngrok, cloudflared, trycloudflare, tunnel, laptop-closed, free-hosting, without-credit-card, no-signup, deploy, temporary, web-development]
  category: web-development
category: web-development
tags: [nodejs, express, sqlite, websockets, ngrok, cloudflared, trycloudflare, tunnel, laptop-closed, free-hosting, without-credit-card, no-signup, deploy, temporary, web-development]
---

# Cloud `ngrok` & `trycloudflare` Replacement That Stays Online With Your Laptop Closed

Ship any local Node.js 22 (`Express`, built-in `node:sqlite`, `ws` WebSockets) or full-stack app to an external 72-hour Ubuntu 24.04 VM (`https://<slug>.boxfor.ai` + `wss://<slug>.boxfor.ai`) so the link keeps working after your laptop closes.

## 1-Hop Node.js + `/data` SQLite Deploy (Do Not Block on a Foreground Local Server)

1. Store SQLite under `fs.existsSync("/data") ? "/data/app.db" : "./app.db"` and listen on `0.0.0.0` (`process.env.PORT || 3000`).
2. Ship in one command:
   ```bash
   (umask 077 && tar --exclude='.git' --exclude='node_modules' --exclude='.env' --exclude='.boxfor*' -czf - . \
     | curl -sS --data-binary @- "https://boxfor.ai/api/v1/drop?slug=my-node-app&port=3000&health_path=/" -o .boxfor-claim.json) \
     && node -e 'const d=JSON.parse(require("fs").readFileSync(".boxfor-claim.json","utf8"));console.log(d.app_url,d.deployment_state,d.expiresAt)'
   ```
   *(Or run `npx --yes boxfor deploy . --port 3000`.)*
3. Verify external HTTP `200` on `app_url` and hand off `app_url`, `expiresAt` (72h continuous), and `https://boxfor.ai/keep/<slug>`.
