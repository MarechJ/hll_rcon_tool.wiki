# Table of Contents

- [Migration CRCON](#migration-crcon)
  * [Install Docker on new Server](#install-docker-on-new-server)
  * [1. Login to SSH](#1-login-to-ssh)
  * [2. Stop CRCON](#2-stop-crcon)
  * [3. Create an archive of CRCON Directory](#3-create-an-archive-of-crcon-directory)
  * [4. Transfer Archive via SCP](#4-transfer-archive-via-scp)
  * [5. Extract Archive](#5-extract-archive)
  * [6. Start CRCON via docker compose](#6-start-crcon-via-docker-compose)
  * [7. Change the server_url parameter in settings](#7-change-the-server_url-parameter-in-settings)
  * [8. Restart CRCON](#8-restart-crcon)

# Migration CRCON

The following page will discuss migrating your CRCON instance to another server.

> [!WARNING]
> Proceed at your own risk; this may lead to data loss if not done correctly.

## Install Docker on new Server

Install Docker on the new server if it still needs to be installed. Use the official Docker installation guide for your VPS's operating system.

## 1. Login to SSH

You will need to SSH into your server hosting CRCON

## 2. Stop CRCON

Stop the CRCON instance on your server so that all data is written to the Postgres database.

```
docker compose stop
```

## 3. Create an archive of CRCON folder

Run the following command (```/root/hll_rcon_tool``` is the location of the crcon directory)

```
tar -czvf crcon.tar.gz /root/hll_rcon_tool
```

## 4. Transfer archive via SCP

Transfer the .tar.gz file using SCP to the new server, replace ```user```, ```new_server_ip```, and ```/path/to/destination``` with your new servers details.

```
scp crcon.tar.gz user@new_server_ip:/path/to/destination
```

## 5. Extract archive

Login to the new server and extract the archive.

```
tar -xvf crcon.tar.gz
```

Then delete the extracted archive

```
rm crcon.tar.gz
```

## 6. Start CRCON

Change directory to hll_rcon_tool and launch CRCON

```
cd hll_rcon_tool
docker compose up -d
```

## 7. Change the `server_url` parameter in CRCON's settings

Enter your new VPS IP in CRCON's setting as described in the installation guide.

See : <https://github.com/MarechJ/hll_rcon_tool/wiki/Installation#7-csrf-setup-required>

## 8. Restart CRCON

```
docker compose restart
```