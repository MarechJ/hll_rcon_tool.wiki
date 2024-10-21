Enter these commands in your terminal shell :
```shell
cd /root/hll_rcon_tool
docker exec -it hll_rcon_tool-postgres-1 bash
psql -U rcon
ALTER USER rcon WITH PASSWORD 'your new password';
exit
exit
```