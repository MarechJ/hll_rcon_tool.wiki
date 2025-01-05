🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Getting Started / [Installation](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation)
***

## Menu
- [Download CRCON](#1-download-crcon)  
- [Create an `.env` file](#2-create-configuration-file-env)  
- [Create a `compose.yaml` file](#3-create-a-docker-compose-file)  
- [Run CRCON for the first time](#4-run-crcon-for-the-first-time)  
- [CSRF Setup](#5-csrf-setup)  
- [Secure CRCON Admin Account](#6-secure-crcon-admin-account)

***

> [!WARNING]  
> Make sure you've read and understood the [Requirements](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Requirements) page before attempting to install CRCON.

## 0. Login to your VPS server via SSH

You'll have to enter commands on the distant VPS using a Secure SHell (SSH) terminal.  
All commands must be validated with by pressing the [Enter] key when entered.

> [!TIP]  
> To enter SSH, Windows users can use the built-in `PowerShell` tool.  
> To launch it, open the Start menu, search for `PowerShell`.  
>  
> You also can use an SSH client :  
> * (Windows) [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/)  
> * (MacOS) "Terminal" (built in), [Terminus](https://terminusapp.com/) (Great mobile and snippets features), [iTerm2](https://iterm2.com/).

#### Entering an SSH session

> [!NOTE]  
> You will get SSH connection IP, port, and "root" user credentials from your VPS provider.  
> If you don't have "root" access, you can use `sudo` to run commands as "root" or run `sudo su -` to become "root".

This example is using Windows's Powershell :  
To connect to the VPS, enter this command (replace `123.123.123.123` with your VPS IP).  
```
ssh root@123.123.123.123
```
You'll get a password prompt.  
Enter the 'root' user's password (it won't display for security reasons), then press the [Enter] key.

> [!NOTE]
> Some Ubuntu Linux distributions disable the `root` user and `/root` folder by default.  
> See [this page](https://documentation.ubuntu.com/server/how-to/security/user-management/)'s instructions if you want to enable "root".  
> In these, your default user is `ubuntu`.  
> Adapt the command above to : `ssh ubuntu@123.123.123.123`  
> As "ubuntu" isn't "root", you'll have to grant him "root"'s permissions using the `sudo`command :  
> Example : `sudo <command> <options> <arguments>`  
> Example (restarting Docker containers) : `sudo docker compose up -d --remove-orphans`

## 1. Download CRCON

1. Get the CRCON files from the [official repository](https://github.com/MarechJ/hll_rcon_tool/)

    ```shell
    git clone https://github.com/MarechJ/hll_rcon_tool.git
    ```
> [!NOTE]
> Being logged as "root", the current working directory should be `/root`.  
> That's where `git` will download you CRCON installation, under `/root/hll_rcon_tool`.  
>  
> You can choose to install it anywhere you'd prefer, but as it is the default place, all the commands given in the documentation will always use `/root/hll_rcon_tool` as default.  
> That's the reason why changing the default installation folder isn't recommended, as it will force you to adapt any further instruction.  
>   
> Some Ubuntu Linux distributions disable the `root` user and `/root` folder by default.  
> In these, your default user is `ubuntu`, using the `/home/ubuntu` folder.  
> You should then find your CRCON in `/home/ubuntu/hll_rcon_tool`.

2. Enter the CRCON folder
    ```shell
    cd /root/hll_rcon_tool
    ```

## 2. Create Configuration file (`.env`)

Now, you're going to create and edit an `.env` file, in which you'll tell CRCON how to connect to your HLL game server(s).  
Here we'll use "nano", a simple text editor that runs in text mode.  

1. Install "nano"
    ```shell
    apt-get update && apt-get install nano
    ```

2. Copy the environnement config file template `default.env` to `.env`
    ```shell
    cp default.env .env
    ```
> [!WARNING]
> Do not edit `default.env`  
> The file you're about to create must be named `.env` or Docker will not detect it.

3. Launch nano to edit the `.env` file
    ```shell
    nano .env
    ```
> [!TIP]
> In nano, you can move the cursor with the arrow keys.

### Edit Configuration Options

You do not have to change all the values. Only these 5 are mandatory :

#### 1. CRCON Database Password (HLL_DB_PASSWORD)

Check the comments in the `.env` file for forbidden characters, such as `%`, `$`, `@` or `!`.  
You may note it somewhere, but you won't have to enter it anywhere to use CRCON.
```Dotenv
HLL_DB_PASSWORD=anythingwithoutanyspace
```

> [!WARNING] 
> Do not change this password if CRCON has been started at least one time :  
> your database would not be accessible anymore.

#### 2. CRCON API Secret (RCONWEB_API_SECRET)

Enter a long string that will be used to scramble users passwords.  
You may note it somewhere, but you won't have to enter it anywhere to use CRCON.
```Dotenv
RCONWEB_API_SECRET=anythingwithoutanyspaceordollarsign
```

> [!WARNING]
> Do NOT change this password if CRCON has been started at least one time :  
> all users passwords would be invalidated.

#### 3. Hell Let Loose Server RCON IP (HLL_HOST)

The RCON IP will be provided by your game server provider.  
```Dotenv
HLL_HOST=123.123.123.123
```

#### 4. Hell Let Loose Server RCON Port (HLL_PORT)

The RCON port will be provided by your game server provider.  
It is NOT the same as the game server port.
```Dotenv
HLL_PORT=12345
```

#### 5. Hell Let Loose Server RCON Password (HLL_PASSWORD)

The RCON password will be provided by your game server provider.
```Dotenv
HLL_PASSWORD=yourrconpassword
```

### Multiserver Configuration (optional)
You can configure up to 10 game servers with CRCON, you will see repeats of the following in the `.env` file:

```Dotenv
#########################################################################################
###                                     SERVER 2                                      ###
#########################################################################################
```

Configure each game server you want to setup (server 1, server 2, etc. repeating the steps above for the 2nd/3rd/... server as necessary)

### Save File

Triple-check there is no space before/after the `=` signs, nor in the values you've set.

If you're using `nano` :  
- save the changes with `Ctrl`+`o` (press the `[Enter]`key to validate)  
- exit nano with `Ctrl`+`x`

## 3. Create a Docker compose file

`docker compose` commands need a special file to know what to do.  
This file will be created from a template.  
If you intend to manage more than one HLL game server, you'll have to modify it to fit your needs.

The `docker-templates/` folder contains two example templates :
- `one-server.yaml` for a single game server ;
- `ten-servers.yaml` for up to 10 game servers.

> [!WARNING] 
> Do not edit these files.

### 1. If you want to manage a single game server

Make a copy of the `one-server.yaml` compose template :

```shell
cp docker-templates/one-server.yaml compose.yaml
```

That's it : go to [4. Run CRCON for the first time !](#4-run-crcon-for-the-first-time)

### 2. If you want to manage 2 (or more) game servers

Make a copy of a compose template, then edit the newly created `compose.yaml` to fit your needs.

You can either :
- (easier) copy `ten-servers.yaml` and delete the parts about servers you don't need (see below).
```shell
cp docker-templates/ten-servers.yaml compose.yaml
```
- copy `one-server.yaml` and add more servers in it (look at `docker-templates/ten-servers.yaml` for examples)
```shell
cp docker-templates/one-server.yaml compose.yaml
```
There are two places that need to be updated for the `compose.yaml` to work properly, according to your number of servers :

#### 1. Networks

The networks section (at the top) must contain a definition for each server.
Add a network for each server you are using (look at docker-templates/ten-servers.yaml for examples)

Example (3 game servers) :
```yaml
networks:
  common:
  server1:
  server2:
  server3:
```

> [!WARNING] 
> Do not delete the `common:` network.

#### 2. Services

The services section defines what containers Docker will actually start when you run commands like `docker compose up -d`, so you need to add a service definition for each server you are willing to run (or delete the ones you don't use).

For example, if you used `one-server.yaml` as your starting template for `compose.yaml` and you wanted to add a 2nd server, you would copy the 2nd server section from `docker-templates/ten-servers.yaml` and add it to your `compose.yaml`.

## 4. Run CRCON for the first time

CRCON is now ready to start and connect to your HLL game server(s).

> [!WARNING]
> Do not think it's over yet, as we MUST secure the default "admin" user account.

Enter these commands :

<table>
<tr>
<th>
Linux
</th>
<th>
Windows
</th>
</tr>
<tr>
<td>

```shell
docker compose up -d --remove-orphans
```

</td>
<td>

```shell
docker volume create redis_data  
docker volume create postgres_data  
docker compose up -d --remove-orphans
```

</td>
</tr>
</table>

> [!NOTE] 
> Launch process will display a *lot* of scrolling text.  
> Don't panic, as you do not have to read/do anything.

If everything went well, you'll see an output similar to (this is an example for a single game server and edited to fit) :  

```shell
❯ docker compose up -d --remove-orphans
[+] Running 8/8
 ✔ Network hll_rcon_tool_common            Created  0.1s
 ✔ Network hll_rcon_tool_server1           Created  0.1s
 ✔ Container hll_rcon_tool-redis-1         Healthy  0.2s
 ✔ Container hll_rcon_tool-postgres-1      Healthy  0.2s
 ✔ Container hll_rcon_tool-maintenance-1   Healthy  0.1s
 ✔ Container hll_rcon_tool-backend_1-1     Healthy  0.1s
 ✔ Container hll_rcon_tool-supervisor_1-1  Started  0.1s
 ✔ Container hll_rcon_tool-frontend_1-1    Started  0.1s
```

If any of the containers report an "Error" status, and/or if you see messages about `Unhealthy` services, something is misconfigured.  
Have a look at [this troubleshooting procedure](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Common-issues-and-their-solutions#crcon-doesnt-start).

## 5. CSRF Setup

Due to inner security checks, we need to declare the VPS IP/port as "secure" to be able to enter the users management tool.  
Failing to do so will result in `CSRF` errors when accessing it.

### 1. Log into CRCON user interface  

> [!NOTE]  
> The CRCON user interface can be reached from all over the world, in any web browser.  
> For example (replace `123.123.123.123` with your VPS IP) :  
> - ***Server 1*** : `http://123.123.123.123:8010/`  
> - ***Server 2*** : `http://123.123.123.123:8011/`  
> - ***Server 3*** : `http://123.123.123.123:8012/`

Default login credentials :  
- Username : `admin`  
- Password : `admin`
  
### 2. Modify the `Server Url` parameter value

Get into the "Others" menu, then open "CRCON Settings" submenu.  
Enter your CRCON URL in the second parameter line ("Server Url").  
Don't forget the leading `http://` and ending `/`
Example : `http://123.123.123.123:8010/`

![image](https://github.com/user-attachments/assets/56b2a91e-17e6-4629-a654-f752bb065135)

### 3. Click on the "SUBMIT" button

### 4. Restart CRCON  

Yes. Restart it. This may sound strange, but it is mandatory :  
to be taken in account, the `Server Url` value you've just set has to be read during the CRCON Docker containers start.  
```shell
docker compose down
docker compose up -d --remove-orphans
```

## 6. Secure CRCON Admin Account

> [!CAUTION]  
> You **MUST** change the "admin" user's default password, as it is insanely insecure.

### 1. Log into CRCON admin interface

> [!NOTE]  
> The CRCON admin interface can be reached from all over the world, in any web browser.  
> For example (replace `123.123.123.123` with your VPS IP) :  
> - ***Server 1*** : `http://123.123.123.123:8010/admin`  
> - ***Server 2*** : `http://123.123.123.123:8011/admin`  
> - ***Server 3*** : `http://123.123.123.123:8012/admin`

> [!NOTE]
> You should be already logged in. If not, the credentials are still `admin`/`admin`.

### 2. Click on `Users`, then on `admin`  

### 3. Change the admin's default password  

### 4. Click on the "SAVE" button

Now the "admin" user account has been secured.

### 5. Create you own users

You now can create as many users as you need, giving them specific roles and permissions.  
- "Superusers" are the only ones who can manage users  
- "Staff" have ALL the usual permissions

> [!TIP]
> If you want to defeat brute force login attempts,  
> you can disable the "admin" user account by unchecking its `Active` status.  
> BUT : first make sure there's at least one user having `Superuser` and `Staff` statuses checked before disabling the "admin" user account.

## 7. Basic configuration is over !

Yes ! You did it ! You now have a fully working and secured CRCON ! Congratulations !

Take your time to explore all the menus.  
You'll find a lot of things to customize.  

Most of the settings are described/explained on their own page and in this Wiki.  
There is a lot of questions/answers about them on Discord, too.

If you have any question (or just want to come and say hi), feel free to join us on Discord.

Have fun !