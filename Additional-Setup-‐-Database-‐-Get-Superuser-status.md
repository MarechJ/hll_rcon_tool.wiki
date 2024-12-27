🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Database ‐ Get Superuser status](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Database-%E2%80%90-Get-Superuser-status)
***

For some reason, you can't administrate CRCON users because no "Superuser" is available.

This command will enable "Superuser" status on any existing "normal" CRCON account,  
this user will then be able to administrate other users in the [Admin panel](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Admin-panel).

(Change `yourusername` to an existing `username` account)

```
docker compose exec -it postgres psql -U rcon -c "UPDATE auth_user SET is_superuser = true WHERE username = 'yourusername';"
```