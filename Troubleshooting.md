# Table of Contents
- [Table of Contents](#table-of-contents)
- [API](#api)
  * [DNS/IP](#dns-ip)
- [Docker](#docker)
  * ['name' does not match any of the regexes: '^x-'](#-name--does-not-match-any-of-the-regexes----x--)

# API
## DNS/IP
If you're finding that you cannot connect to the CRCON API, trying using the IP Address versus the DNS.

# Docker
## 'name' does not match any of the regexes: '^x-'
You're running an older version of ```docker-compose```, use ```docker compose``` instead.

```
ERROR: The Compose file './docker-compose.yml' is invalid because:
'name' does not match any of the regexes: '^x-'
```