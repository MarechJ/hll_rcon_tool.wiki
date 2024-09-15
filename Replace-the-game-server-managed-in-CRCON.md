# Table of Contents

- [Replace the game server managed in CRCON](#crcon-migration)
  - [Enter a SSH session on your VPS](https://github.com/MarechJ/hll_rcon_tool/wiki/Replace-the-game-server-managed-in-CRCON#1-enter-a-ssh-session-on-your-vps)
  - [Edit your `.env` file](https://github.com/MarechJ/hll_rcon_tool/wiki/Replace-the-game-server-managed-in-CRCON#2-edit-your-env-file)
  - [Restart CRCON](https://github.com/MarechJ/hll_rcon_tool/wiki/Replace-the-game-server-managed-in-CRCON#3-restart-crcon)

# Replace the game server managed in CRCON

## 1. Enter a SSH session on your VPS
Launch the "PowerShell" tool you'll find in your Windows start menu.

type in :
 ```
ssh root@123.123.123.123
```
(replace 123.123.123.123 with your VPS IP)  
Validate by pressing the `[enter]` key

You'll get a password prompt.  
Enter you VPS "root" user's password  
(it won't be displayed for security reasons)  
validate by pressing the `[enter]` key

## 2. Edit your `.env` file

Enter these commands :
```shell
nano /root/hll_rcon_tool/.env
```
validate by pressing the `[enter]` key

If you get some message about "nano isn't installed", use these commands to install it (these are for a Debian-based Linux distribution, like Ubuntu. Search for their equivalents if you're using another Linux flavor) : 
```shell
apt-get update
apt-get install nano
```

Navigate through the file with the "arrow" keys.
You're searching for this part :
```
########################################
###           SERVER 1               ###
########################################
```
Change the three parameters you'll find under it so they match your "new" game server's infos :
- `HLL_HOST=` is the game server RCON IP (should be the same as the game server IP) ;
- `HLL_PORT=` is the game server RCON port ;
- `HLL_PASSWORD=` is the game server RCON password.

Double check your entered values and make sure there is no spaces before/after the `=` sign.

To save the changes :
press `[Ctrl]` + `o`  
do NOT change the file name, just press the `[Enter]`key to confirm  
press `[Ctrl]` + `x` to exit the text editor

## 3. Restart CRCON
Enter these lines one by one  
(each one must be validated by pressing the `[enter]` key) :
```
cd /root/hll_rcon_tool
docker compose down
docker compose up -d
```

## That's it !
Your CRCON will restart and display the "new" game server infos.