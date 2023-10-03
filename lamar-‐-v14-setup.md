# Docker

*Note: The built in lavalink server does not work*

## CLI

```cmd
docker pull ghcr.io/serversmp-github/lamar:v14

docker run --name="lamar-v14" -p=3000:3000 -v=/docker/bot/settings:/app/settings ghcr.io/serversmp-github/lamar:v14
```

## Compose

Make a file called `docker-compose.yml`
```yml
services:
  serversmp_bot:
    container_name: lamar-v14
    image: ghcr.io/serversmp-github/lamar:v14 
    restart: unless-stopped
    ports:
      - 3000:3000
    volumes:
      - /docker/bot/settings:/app/settings
```
And then run `docker-compose up -d`

# Local (Windows, Linux, MacOS)

*(Need nodejs v18)*
```
npm i

node index.js
```

# Replit

maybe il make wiki for this

# Glitch

maybe il make wiki for this

# Heroku

maybe il make wiki for this