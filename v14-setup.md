# Docker

## CLI
`docker pull ghcr.io/serversmp-github/bot:v14`

## Compose

```yml
services:
  serversmp_bot:
    container_name: bot-v14
    image: ghcr.io/serversmp-github/bot:v14 
    restart: unless-stopped
    ports:
      - 3000:3000
    volumes:
      - /docker/bot/settings:/app/settings
```
and run `docker-compose up -d`

# Local (Windows, Linux, MacOS)

# Replit

# Glitch

Heroku