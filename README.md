## 👋 Welcome to n8n 🚀

Workflow automation tool with visual editor

## 📋 Description

n8n is a workflow automation tool with a visual editor. You wire triggers,
HTTP requests, databases and third-party services together into workflows and
let it run them on a schedule or on demand. This stack runs n8n with a
PostgreSQL backend for executions, credentials and workflows, published on the
host nginx proxy.

## 🚀 Services

- **app**: n8nio/n8n:latest

### Infrastructure Components

- **n8n-db**: PostgreSQL database

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/n8n/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/n8n" ~/.local/srv/docker/n8n
cd ~/.local/srv/docker/n8n
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install n8n
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
ENCRYPTION_KEY=replace-with-a-random-32-byte-hex-string
DB_USER_NAME=n8n
DB_USER_PASS=replace-with-a-random-password
N8N_PROTOCOL=http
N8N_EDITOR_BASE_URL=http://n8n.example.com:64264
N8N_WEBHOOK_URL=http://n8n.example.com:64264/
N8N_SECURE_COOKIE=false
EMAIL_SERVER_HOST=172.17.0.1
EMAIL_SERVER_PORT=587
EMAIL_SERVER_LOGIN_NAME=
EMAIL_SERVER_LOGIN_PASS=
EMAIL_SERVER_MAIL_FROM=no-reply@example.com
```

`ENCRYPTION_KEY` encrypts every credential n8n stores. Change it and all
previously stored credentials become unreadable, so keep it and back it up
alongside the database. `N8N_EDITOR_BASE_URL` and `N8N_WEBHOOK_URL` are the
addresses n8n bakes into links, the default file points them at the published
host address.

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64264` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

The proxy variants hardcode the TLS settings n8n needs behind a terminating
proxy: `N8N_PROTOCOL=https`, `N8N_EDITOR_BASE_URL` and `WEBHOOK_URL` on
`https://${BASE_HOST_NAME:-$HOSTNAME}`, and `N8N_SECURE_COOKIE=true`. Without
those, the editor redirects you back to HTTP and the login cookie is dropped.
The default file keeps plain HTTP because it is served directly.

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64264

## 📂 Volumes

- `./volumes/data/n8n` - n8n runtime state, including the encryption key file
  and the `~/.n8n` configuration
- `./volumes/db/postgres/n8n` - Database data, this is where workflows,
  credentials and execution history live

## 🔐 Security

- Set `ENCRYPTION_KEY` to a random value before the first start, it encrypts
  every stored credential
- Never change or lose `ENCRYPTION_KEY`, stored credentials cannot be recovered
  without it, back it up together with the database
- Complete the owner setup wizard on first visit, the instance is open to
  anyone who reaches the port until you do
- Keep `N8N_SECURE_COOKIE=true` behind the proxy so the session cookie is not
  sent over plain HTTP
- Workflows frequently hold API keys and database credentials, treat the
  database as a secret
- Use HTTPS via the reverse proxy in production
- PostgreSQL is reachable only on the internal project network, no port is
  published for it
- Keep both volumes on backed-up storage
- Regularly update Docker images for security patches

## 🔍 Logging

```shell
docker compose --env-file .env logs -f app
```

## 🛠️ Management

```bash
# Start services
docker compose --env-file .env up -d

# Stop services
docker compose --env-file .env down

# Update to latest images
docker compose --env-file .env pull && docker compose --env-file .env up -d

# View logs
docker compose --env-file .env logs -f

# Restart services
docker compose --env-file .env restart
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄
