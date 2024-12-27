🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Database ‐ Get Superuser status](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Database-%E2%80%90-Get-Superuser-status)
***

For some reason, you can't administrate CRCON users because no "Superuser" is available.

### Method 1

This command will enable "Superuser" status on any existing "normal" CRCON account,  
this user will then be able to administrate other users in the [Admin panel](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Admin-panel).

(Change `yourusername` to an existing `username` account)

```
docker compose exec -it postgres psql -U rcon -c "UPDATE auth_user SET is_superuser = true WHERE username = 'yourusername';"
```

### Method 2

These commands will allow to reset an account password.

Note : You now can change your password in CRCON's UI (from v11.0.0)

1. Get Docker backend container instance name
```
docker ps
```
Typically `hll_rcon_tool-backend_1-1`

2. Enter backend container bash
```
docker exec -it <container_name> bash
```

3. Reset account password
```
python rconweb/manage.p changepassword
```

### Method 3

These commands will allow to create a new Superuser

1. Get Docker backend container instance name
```
docker ps
```
Typically `hll_rcon_tool-backend_1-1`

2. Enter backend container bash
```
docker exec -it <container_name> bash
```

3. Create a new Superuser
```
python rconweb/manage.p createsuperuser
```