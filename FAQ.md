The following are frequently asked questions gathered over time. Use https://ecotrust-canada.github.io/markdown-toc/ to generate Table of Contents

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Access](#access)
  * [I'm locked out of CRCON Admin; how do I set a superuser?](#i-m-locked-out-of-crcon-admin--how-do-i-set-a-superuser-)
- [Configuration](#configuration)
  * [How do I configure whitelists with flags?](#how-do-i-configure-whitelists-with-flags-)
- [Docker](#docker)
- [Cloudflare](#cloudflare)

# Access
## I'm locked out of CRCON Admin; how do I set a superuser?
```
docker exec -it hll_rcon_tool-postgres-1 bash

psql -U rcon

UPDATE auth_user SET is_superuser = true WHERE username = 'yourusername';

\q

exit
```

# Configuration
## How do I configure whitelists with flags?
You can copy-paste any Unicode emoji as

```
"whitelist_flags": [ "🚨" ],
```

# Docker

# Cloudflare