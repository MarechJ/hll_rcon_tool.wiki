# Table of Contents

- [Table of Contents](#table-of-contents)
  * [Setting up Cloudflare's cloudflared](#setting-up-cloudflare-s-cloudflared)


# Setting up Cloudflare's cloudflared
The following guide will help you setup Cloudflare's Zero Trust application service tunnel called cloudflared. Typically this is used to secure internal applications using the Zero Trust authentication system, of which you can utilize Google/Microsoft authentication.


## 1. Sign up for Cloudflare
You'll need a Cloudflare account, and you will also need a domain name setup on cloudflare.

Ensure you have access Zero Trust section so that it's setup in your account.

## 2. Add cloudflared to docker-compose.yml 
The cloudflared service needs to be configured in your docker-compose.yml file.

```
tunnel:
    container_name: cloudflared-tunnel
    image: cloudflare/cloudflared
    restart: unless-stopped
    command: tunnel run
    environment:
      - TUNNEL_TOKEN=mytokengoeshere
```

## 3. Configure Application on Cloudflare
This needs to be written up but here's quick guide.

https://fossengineer.com/selfhosting-cloudflared-tunnel-docker/