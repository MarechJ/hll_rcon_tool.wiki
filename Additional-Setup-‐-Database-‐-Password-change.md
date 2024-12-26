🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Database ‐ Password change](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Database-%E2%80%90-Password-change)
***

You changed your PostgreSQL database password in `.env` while the database has already been used ?  
Now your CRCON can't access it anymore, as the database container still expects the "old" password.

This command can change the database password to match the one you've set for `HLL_DB_PASSWORD=` in the `.env` file.

:warning: Prohibited characters for `HLL_DB_PASSWORD=`: any space or `%`

```shell
cd /root/hll_rcon_tool
docker compose exec -it postgres psql -U rcon -c "ALTER USER rcon WITH PASSWORD 'YourNewPassword';"
```