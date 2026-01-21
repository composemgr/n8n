## 👋 Welcome to n8n 🚀

n8n - Workflow automation platform (Zapier/Make alternative)

## 📋 Description

n8n is a fair-code workflow automation platform that allows you to connect anything to everything. Build powerful workflows to automate tasks across 200+ apps and services.

## 🚀 Services

- **app**: n8n workflow engine (`n8nio/n8n:latest`)
- **db**: PostgreSQL database (`postgres:16-alpine`)

## 📦 Installation

### Using curl
```shell
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/n8n/main/docker-compose.yaml" | docker compose -f - up -d
```

### Using git
```shell
git clone "https://github.com/composemgr/n8n" ~/.local/srv/docker/n8n
cd ~/.local/srv/docker/n8n
docker compose up -d
```

### Using composemgr
```shell
composemgr install n8n
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
BASE_HOST_NAME=n8n.example.com
BASE_DOMAIN_NAME=example.com

# Encryption (generate: openssl rand -hex 32)
ENCRYPTION_KEY=changeme_encryption_key

# Database
DB_USER_NAME=n8n
DB_USER_PASS=changeme_db_password
DB_CREATE_DATABASE_NAME=n8n

# SMTP
EMAIL_SERVER_HOST=172.17.0.1
EMAIL_SERVER_PORT=587
EMAIL_SERVER_MAIL_FROM=n8n@example.com
```

## 🌐 Access

- **n8n UI**: http://localhost:5678 (from Docker host)
- **Production**: https://n8n.example.com (with reverse proxy)

### First Time Setup
1. Access the UI at http://localhost:5678
2. Create your admin account
3. Start building workflows!

## 📂 Volumes

- `./rootfs/data/n8n` - Workflow data and credentials
- `./rootfs/db/postgres/n8n` - Database files

## 🔐 Security

- Change `ENCRYPTION_KEY` immediately
- Use strong database passwords
- Configure proper authentication
- Set up HTTPS with reverse proxy
- Enable 2FA for admin accounts
- Regular backups of workflow data

## 🔍 Logging

```shell
docker compose logs -f app
docker compose logs -f db
```

## 🛠️ Management

### Access n8n CLI
```shell
docker compose exec app n8n --help
```

### Backup workflows
```shell
# Via UI: Settings → Export
# Or backup the data directory
tar czf n8n-backup-$(date +%Y%m%d).tar.gz rootfs/
```

### Update
```shell
docker compose pull
docker compose up -d
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+
- 512MB+ RAM recommended
- PostgreSQL 13+

## 🆘 Troubleshooting

### Workflows not executing
```shell
# Check app logs
docker compose logs app

# Verify database connection
docker compose exec db pg_isready
```

### Can't access UI
```shell
# Verify port binding
docker compose ps
ss -tlnp | grep 5678
```

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄
