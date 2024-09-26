# Table of Contents

- [Migrate CRCON to another VPS](#https://github.com/MarechJ/hll_rcon_tool/wiki/Migrating#migrate-crcon-to-another-vps)
- On your "old" VPS
  * [1. Login to SSH](#1-login-to-ssh)
  * [2. Stop CRCON](#2-stop-crcon)
  * [3. Create an archive of CRCON Directory](#3-create-an-archive-of-crcon-directory)
  * [4. Transfer Archive via SCP](#4-transfer-archive-via-scp)
- On your "new VPS
  * [5. Login to SSH](#5-login-to-ssh)
  * [6. Check software requirements on the "new" VPS](#6-check-software-requirements-on-the-new-vps)
  * [7. Extract Archive](#5-extract-archive)
  * [8. Start CRCON](#6-start-crcon)
  * [9. Change the server_url parameter in CRCON's settings](#7-change-the-server_url-parameter-in-crcons-settings)
  * [10. Change urls in Scorebot config](#7-change-the-server_url-parameter-in-crcons-settings)
  * [11. Restart CRCON](#8-restart-crcon)

# Migrate CRCON to another VPS

Here's the procedure to migrate your CRCON instance to another server.

> [!WARNING]
> Proceed at your own risk : this may lead to data loss if not done correctly.

## On your "old" VPS

### 1. Login to SSH

On your "old" VPS :  
Follow the [Login to your VPS server via SSH](https://github.com/MarechJ/hll_rcon_tool/wiki/Installation#1-login-to-your-vps-server-via-ssh) instructions on the installation manual to enter an SSH session.

### 2. Stop CRCON

On your "old" VPS :  
Stop the CRCON instance to ensure there is no data getting in/out the Postgres database.
```
cd /root/hll_rcon_tool
docker compose stop
```
Note : `/root/hll_rcon_tool` is the location of the crcon directory. Yours may be installed elsewhere.

### 3. Create an archive of CRCON folder

```
tar -czvf crcon.tar.gz /root/hll_rcon_tool
```

> [!WARNING]
> You can choose to send the whole `hll_rcon_tool` uncompressed folder to a new computer.
> You may face file permissions issues **if the files are stored on a Windows computer** while transiting.
> Some of them will loose the "execution" bit, leading to a non-working CRCON.
> To fix it, you'll have to execute a `chmod +x` command on :
> - `hll_rcon_tool/entrypoint.sh`
> - `hll_rcon_tool/manage.py`
> - `hll_rcon_tool/rcongui/entrypoint.sh`
> - `hll_rcon_tool/rconweb/manage.py`

### 4. Transfer archive via SCP

Transfer the `crcon.tar.gz` file using SCP to the new server.

Replace `user` and `new_server_ip` with your "new" VPS root credentials.

```
scp crcon.tar.gz user@new_server_ip:/root
```

(Optional) delete the archive
```
rm crcon.tar.gz
```

## On your "new" VPS

### 5. Login to SSH

On your "old" VPS :  
Follow the [Login to your VPS server via SSH](https://github.com/MarechJ/hll_rcon_tool/wiki/Installation#1-login-to-your-vps-server-via-ssh) instructions on the installation manual to enter an SSH session.

### 6. Check software requirements

You must have Docker and the Docker `compose` plugin installed on your "new" VPS.

Follow the [Software requirements](https://github.com/MarechJ/hll_rcon_tool/wiki/Installation#software-requirements) instructions on the installation manual.

### 7. Extract archive

On your "new" VPS :  
Follow the [Login to your VPS server via SSH](https://github.com/MarechJ/hll_rcon_tool/wiki/Installation#1-login-to-your-vps-server-via-ssh) instructions on the installation manual to enter an SSH session.

Extract the archive
```
tar -xvf crcon.tar.gz
```

(Optional) delete the extracted archive
```
rm crcon.tar.gz
```

### 8. Start CRCON

Enter the `hll_rcon_tool` folder and launch CRCON.
```
cd hll_rcon_tool
docker compose up -d
```

### 9. Change the `server_url` parameter in CRCON's settings

Enter your new VPS IP in CRCON's settings, as described in the installation guide.

See : <https://github.com/MarechJ/hll_rcon_tool/wiki/Installation#7-csrf-setup-required>

### 10 (optional). Change urls in Scorebot config

Enter your new VPS IP in Scorebot's settings :
- `base_api_url`
- `base_scoreboard_url`

### 11. Restart CRCON

```
docker compose down
docker compose up -d
```