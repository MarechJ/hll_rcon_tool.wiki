🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Backup and restore settings](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Backup-and-restore-settings)
***

## Backup settings

Maybe you want to reinstall CRCON, but want to start a new database ?  
As the user settings are stored in the database, if you want to keep them the same on your new CRCON, you'll have to copy/paste ALL the usersettings from the "old" to the "new" CRCON UI.  
That could be very time-consuming.

This command will export all user settings from the database to a unique JSON file that will be located in CRCON's `config/` folder.  
You'll then be able to import this file in you new CRCON as easily.

As you can guess, the `1` number in the line asks for game server #1 user settings.  
If you're managing more than one game server in your CRCON, you'll have to repeat the command using `2`, `3`, etc.

```shell
docker compose exec -it backend_1 python -m rcon.cli get_user_settings 1 /config/backup_settings_1.json
```

## Restore settings

This command is the reverse of the above one.  
If you're managing more than one game server in your CRCON, you'll have to repeat the command using `2`, `3`, etc.

```shell
docker compose exec -it backend_1 python -m rcon.cli set_user_settings 1 /config/backup_settings_1.json
```