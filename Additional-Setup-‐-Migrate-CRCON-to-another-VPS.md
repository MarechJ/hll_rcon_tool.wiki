🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Migrate CRCON to another VPS](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Migrate-CRCON-to-another-VPS)
***

# Table of Contents

- [Migrate CRCON to another VPS](#https://github.com/MarechJ/hll_rcon_tool/wiki/Migrating#migrate-crcon-to-another-vps)
- On your "old" VPS
  * [1. Login to SSH](#1-login-to-ssh)
  * [2. Stop CRCON](#2-stop-crcon)
  * [3. Create an archive of CRCON folder](#3-create-an-archive-of-crcon-folder)
  * [4. Transfer archive via SCP](#4-transfer-archive-via-scp)
- On your "new" VPS
  * [5. Login to SSH](#5-login-to-ssh)
  * [6. Check software requirements](#6-check-software-requirements)
  * [7. Extract archive](#7-extract-archive)
  * [8. Start CRCON](#8-start-crcon)
  * [9. Change the server_url parameter in CRCON's settings](#9-change-the-server_url-parameter-in-crcons-settings)
  * [10. Change urls in Scorebot config](#10-optional-change-urls-in-scorebot-config)
  * [11. Restart CRCON](#11-restart-crcon)

# Migrate CRCON to another VPS

Here's the procedure to migrate your CRCON instance to another server.

> [!WARNING]
> Proceed at your own risk : this may lead to data loss if not done correctly.

## On your "old" VPS

### 1. Login to SSH

See [this guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Troubleshooting-&-Help-%E2%80%90-Common-procedures-%E2%80%90-How-to-enter-a-SSH-terminal) to get into a SSH terminal prompt.

> [!NOTE]
> We'll assume you have installed CRCON in its default `/root/hll_rcon_tool` folder, following the [installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#installing-crcon).  
Adapt the commands given below if necessary.

### 2. Stop CRCON

Stop the CRCON instance to ensure there is no data getting in/out the Postgres database.
```shell
cd /root/hll_rcon_tool
docker compose down
```
Note : `/root/hll_rcon_tool` is the location of the crcon directory. Yours may be installed elsewhere.

### 3. Create an archive of CRCON folder

```shell
tar -czvf crcon.tar.gz /root/hll_rcon_tool
```

> [!WARNING]
> You can choose to send the whole `hll_rcon_tool` uncompressed folder to a new computer.  
> You may face file permissions issues **if the files are stored on a Windows computer** while transiting.  
> Some of them will loose the "execution" bit, leading to a non-working CRCON.  
> To fix it, you'll have to execute `chmod` commands :
> ```shell
> chmod +x /root/hll_rcon_tool/entrypoint.sh
> chmod +x /root/hll_rcon_tool/manage.py
> chmod +x /root/hll_rcon_tool/rcongui/entrypoint.sh
> chmod +x /root/hll_rcon_tool/rconweb/manage.py
> ```

### 4. Transfer archive via SCP

Transfer the `crcon.tar.gz` file using SCP to the new server.

Replace `user` and `new_server_ip` with your "new" VPS root credentials.

```shell
scp crcon.tar.gz user@new_server_ip:/root
```
You'll get a password prompt.  
Enter the "root" user's password (it won't display for security reasons), then press the [Enter] key.

(Optional) delete the archive
```shell
rm crcon.tar.gz
```

## On your "new" VPS

### 5. Login to SSH

See [this guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Troubleshooting-&-Help-%E2%80%90-Common-procedures-%E2%80%90-How-to-enter-a-SSH-terminal) to get into a SSH terminal prompt.

> [!NOTE]
> We'll assume you have installed CRCON in its default `/root/hll_rcon_tool` folder, following the [installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#installing-crcon).  
Adapt the commands given below if necessary.

### 6. Check software requirements

You must have Docker and the Docker `compose` plugin installed.

Follow the [Software requirements](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Requirements#software-requirements) instructions on the installation manual.

### 7. Extract archive

Enter the `/root` folder and extract the archive
```shell
cd /root
tar -xvf crcon.tar.gz
```

(Optional) delete the extracted archive
```shell
rm crcon.tar.gz
```

### 8. Start CRCON

Enter the `hll_rcon_tool` folder and launch CRCON.
```shell
cd hll_rcon_tool
docker compose up -d
```

### 9. Change the `server_url` parameter in CRCON's settings

Enter your new VPS IP in CRCON's settings, as described in the [installation](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#5-csrf-setup) guide.

### 10 (optional). Change urls in Scorebot config

Enter your new VPS IP in [Scorebot's settings](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Scorebot) :
- `base_api_url`
- `base_scoreboard_url`

### 11. Restart CRCON

```shell
docker compose down
docker compose up -d
```