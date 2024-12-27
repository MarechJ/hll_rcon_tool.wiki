🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Database ‐ Get Superuser status]()
***

This command will enable "Superuser" status on an existing CRCON account

(Change 'yourusername' to an existing 'username' account)

```
docker compose exec -it postgres psql -U rcon -c "UPDATE auth_user SET is_superuser = true WHERE username = 'yourusername';"
```