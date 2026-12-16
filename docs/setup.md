# Setup

## 1. Server

Create an Oracle Cloud Always Free ARM instance with Ubuntu. Keep inbound firewall rules minimal: SSH only.

## 2. Docker

Install Docker, create a `.env` file with a strong `WEBUI_SECRET_KEY`, then run:

```bash
docker compose up -d
```

Open WebUI should listen only on `127.0.0.1:3000`.

## 3. Private admin creation

Before publishing the hostname, create the first admin account privately through an SSH tunnel:

```bash
ssh -L 3000:127.0.0.1:3000 ubuntu@YOUR_SERVER_IP
```

Open `http://localhost:3000`, create the admin account, then disable sign ups.

## 4. Cloudflare Tunnel

Move DNS to Cloudflare, create a tunnel, route `ai.example.com` to `http://127.0.0.1:3000`, and run cloudflared as a systemd service.

## 5. Model connections

Add NVIDIA and OpenRouter connections in Open WebUI Admin Settings. Paste API keys directly into Open WebUI. Never commit keys to Git.

## 6. Curate models

Disable paid, duplicate, tiny, batch and utility models. Keep a short list: fast daily model, stronger reasoning model, vision model, free router and one coding alternative.

## 7. iPhone web app

Open the site in Safari, log in, Share, Add to Home Screen.
