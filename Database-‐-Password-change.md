Enter these commands in your terminal shell :
```shell
cd /root/hll_rcon_tool
docker exec -it hll_rcon_tool-postgres-1 bash
psql -U rcon
ALTER USER rcon WITH PASSWORD 'your new password';
exit
exit
```

Same thing (oneliner)
```shell
cd /root/hll_rcon_tool
docker compose exec -it postgres psql -U rcon -c "ALTER USER rcon WITH PASSWORD 'your new password';"
```