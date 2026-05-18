# Annas Ollama Gemma WebUI Stack

Single-folder project to run Gemma on Ollama with Open WebUI, then expose it publicly with NGINX + Let's Encrypt.

Suggested GitHub repo name: annas-ollama-openwebui-stack

## 1) What this project contains

- docker-compose.yml: Open WebUI container mapped to host port 3001
- .env.example: environment template
- nginx/ai.annasali.cloud.conf: reverse-proxy config for HTTP + HTTPS
- .gitignore: excludes runtime data and secrets

## 2) Prerequisites

- macOS with Homebrew
- Ollama installed and running
- Docker runtime running (Docker Desktop or Colima)
- Domain A record already pointing to your public IP:
  - ai.annasali.cloud -> your WAN IP
- Router port forwarding:
  - 80 -> 192.168.100.3:80
  - 443 -> 192.168.100.3:443

## 3) Start Ollama + pull Gemma 4

Run:

```bash
ollama serve
```

In another terminal:

```bash
ollama pull gemma4:e4b-it-q4_K_M
ollama list
```

Expected model in `ollama list`:

```bash
gemma4:e4b-it-q4_K_M
```

## 4) Start Open WebUI

From this folder:

```bash
cd ~/projects/personal/annas-ollama-openwebui-stack
docker compose up -d
docker compose ps
curl -I http://127.0.0.1:3001
```

Open locally:

http://192.168.100.3:3001

## 5) Install and configure NGINX

Install and start NGINX:

```bash
brew install nginx
brew services start nginx
```

Copy the provided vhost config into Homebrew NGINX servers dir:

```bash
cp nginx/ai.annasali.cloud.conf /opt/homebrew/etc/nginx/servers/ai.annasali.cloud.conf
```

Validate and reload:

```bash
/opt/homebrew/bin/nginx -t
brew services restart nginx
```

Validate HTTP:

```bash
curl -I http://ai.annasali.cloud
```

## 6) Issue TLS certificate with Certbot

Install certbot:

```bash
brew install certbot
```

Stop nginx temporarily and issue cert (HTTP challenge):

```bash
brew services stop nginx
sudo certbot certonly --standalone -d ai.annasali.cloud --preferred-challenges http
brew services start nginx
```

## 7) Fix cert permissions for Homebrew NGINX

Homebrew NGINX runs as your user and must read Let's Encrypt files.

```bash
sudo chmod 755 /etc/letsencrypt /etc/letsencrypt/live /etc/letsencrypt/archive
sudo chmod 755 /etc/letsencrypt/live/ai.annasali.cloud /etc/letsencrypt/archive/ai.annasali.cloud
sudo chmod 644 /etc/letsencrypt/live/ai.annasali.cloud/fullchain.pem
sudo chmod 644 /etc/letsencrypt/archive/ai.annasali.cloud/fullchain*.pem
sudo chmod 600 /etc/letsencrypt/live/ai.annasali.cloud/privkey.pem
sudo chmod 600 /etc/letsencrypt/archive/ai.annasali.cloud/privkey*.pem
```

Reload NGINX:

```bash
/opt/homebrew/bin/nginx -t
brew services restart nginx
```

## 8) Validate HTTPS end-to-end

```bash
lsof -nP -iTCP:443 -sTCP:LISTEN
curl -I https://ai.annasali.cloud
```

Expected result includes:

- HTTP/1.1 200 OK
- Server: nginx

## 9) Security hardening checklist

- Set WEBUI_AUTH=True in docker-compose.yml before exposing publicly
- Add basic allowlist / auth policy in NGINX if this is private-use only
- Keep private key at mode 600
- Do not commit .env, certs, or data directory

## 10) Daily operations

Start/stop app:

```bash
cd ~/projects/personal/annas-ollama-openwebui-stack
docker compose up -d
docker compose down
```

Check logs:

```bash
docker compose logs -f open-webui
tail -f /opt/homebrew/var/log/nginx/error.log
```

Renew certificate:

```bash
sudo certbot renew
brew services restart nginx
```

## 11) Quick troubleshooting

- Blank page on port 80/443:
  - Verify upstream works: curl -I http://192.168.100.3:3001
  - Verify NGINX config: /opt/homebrew/bin/nginx -t
  - Verify listener: lsof -nP -iTCP:80 -sTCP:LISTEN and lsof -nP -iTCP:443 -sTCP:LISTEN
- HTTPS not starting:
  - Check permission errors in /opt/homebrew/var/log/nginx/error.log
- Domain not resolving:
  - Check A record and WAN IP match

## 12) Push to GitHub (SSH)

```bash
cd ~/projects/personal/annas-ollama-openwebui-stack
git init
git add .
git commit -m "Initial commit: Ollama Gemma + Open WebUI + NGINX + TLS runbook"
```

Set repo to always use your personal SSH key:

```bash
git config core.sshCommand "ssh -i ~/.ssh/id_ed25519_personal -o IdentitiesOnly=yes"
```

Create and push with GitHub CLI:

```bash
gh repo create annas-ollama-openwebui-stack --public --source . --remote origin --push
```
