🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Getting Started / [Installation](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation)
***

## Menu

[Installation requirements](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#installation-requirements)  
- [Hardware](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#hardware-requirements)  
- [Software](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#software-requirements)  
  - [git](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#1-git) - [Docker Engine](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#2-docker-engine) - [Compose plugin for Docker](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#3-compose-plugin-for-docker)
- [Installing CRCON](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#installing-crcon)  
  - [Download CRCON](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#1-download-crcon) - [Create an .env file](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#2-create-configuration-file-env) - [Create a compose.yaml file](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#3-create-a-docker-compose-file) - [Run CRCON for the first time](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#4-run-crcon-for-the-first-time) - [CSRF Setup](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#6-csrf-setup-required) - [Secure CRCON Admin Account](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#8-secure-crcon-admin-account)

# Installation requirements

## Minimum skills

"I don't know anything about VPS, Linux, console commands, coding and such..."

Relax :
- You'll only need *very limited* shell skills. Every step is explained in detail, with examples.
- A ***lot*** of usual CRCON related questions have already found an answer on the CRCON's Discord.
- Most commands/error messages can be Googled.

## Install it on a VPS, not on your home PC

CRCON is designed to run permanently (24/7) as a website, being accessible on the Internet for your players (to access public stats) and game server admins (to manage the games).

Why is it designed this way :

- Your users only need a web browser to access CRCON ;
- You don't have to give access to the game server's provider services or RCON password  
(you should never give these, as any admin action taken outside CRCON won't be logged) ;
- It provides a centralized database for game server data (logs, etc.) ;
- It allows to keep a record/log of all admin actions.

So, we strongly suggest you **rent a (cheap) VPS to host your CRCON** !  
If you still decide to install it on a home computer, keep in mind you'll have to :

- run your computer 24/7  
*Think about noisy fans, hardware maintenance and electricity bills.  
Sum it up : renting a low-end VPS will be cheaper* ;
- open your home internet access and let people connect to your computer.  
*This requires real network management knowledge and could lead to security risks.*

## Hardware requirements

- Minimum : 2 CPU cores and 6GB of RAM.
- **Recommended : 4 CPU cores and 8GB of RAM.**
- Regarding drive space, the CRCON database of a game server where 95+ players connect for 10 hours per day may grow up to 20 GB in a year. As it's not easy to shrink it, you are advised to select an hosting plan with >50 GB of storage.

> [!TIP]  
> - Some VPS providers rent this kind of services for ~$5-10/month.  
> - If you're unfamiliar with Linux, pick a VPS plan using a popular distribution, like [Debian](https://www.debian.org/) or [Ubuntu server](https://ubuntu.com/server).  
> - Some VPS providers even offer free installation of linux distributions in which Docker is already activated.  

> [!NOTE]
> You *can* run CRCON on as little as 3.x GB of RAM, but as it's not easy to increase the amount of RAM your VPS has, it's better to pad it a little bit. The more game servers you manage within a CRCON install, the more RAM/CPU/storage you'll need.

## Software requirements

You can install CRCON on any operating system/architecture that is able to run [Docker engine](https://docs.docker.com/engine/) and Docker [Compose](https://docs.docker.com/compose/) plugin.  

Unless you have a really good reason not to do so, **you should use Linux**.  
This will ensure better tech support when you'll search for help on Google, as Docker and CRCON userbases are very scarce on Windows.  
If you *really* need to run it on Windows and have no other option, try using [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install).

> [!NOTE]
> We provide pre-built Docker images for `linux/amd64` and `linux/arm64`.  
If you use a different operating system or architecture, you will need to [build your own images](https://github.com/MarechJ/hll_rcon_tool/wiki/Developer-Guides-%E2%80%90-Building-your-own-Docker-images).

### 0. Login to your VPS server via SSH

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

To connect to the VPS, enter this command (replace `123.123.123.123` with your VPS IP).  
```
ssh root@123.123.123.123
```
You'll get a password prompt.
Enter the 'root' user's password (it won't display for security reasons), then press the [Enter] key.

### 1. git

*(optional but highly recommended)* : <https://git-scm.com/downloads>  

> [!WARNING]  
> If you don't want to use `git` :  
> - Download the [latest release in .zip format](https://github.com/MarechJ/hll_rcon_tool/releases/latest) and install CRCON manually.  
> - You won't be able to update CRCON as easily as with `git`.

You can check if `git` is installed by entering this command :  

```shell
git version
```  

You should get a reply like `git version 2.34.1`
  
If not : install `git` by entering this command :  

```shell
apt install git-all
```

### 2. Docker Engine

(Community edition) : <https://docs.docker.com/engine/install/>  

> [!WARNING]
> You can also try to use [Docker Desktop](https://www.docker.com/products/docker-desktop/), but you may encounter issues with nested virtualization, depending on your computer/server/VPS.

You can check if `Docker engine` is installed by entering this command :  

```shell
docker version
```  

You should get a (multiline) reply like `Client: Docker Engine - Community - Version 26.1.0...`
  
If not : install `Docker` following the instructions on :  
[https://docs.docker.com/engine/install/debian/](https://docs.docker.com/engine/install/debian/)

### 3. Compose plugin for Docker

Source : <https://docs.docker.com/compose/>  
  
> [!CAUTION]
> `docker-compose` has been deprecated in july 2023, **errors WILL occur** if you try to use it.
  
You can check if Docker `Compose` plugin is installed by entering this command :  

```shell
docker compose version
```  

You should get a reply like `Docker Compose version v2.26.1`
  
If not : install the Docker `Compose` plugin by entering this command :  

```shell
apt install docker-compose-plugin
```

### 4. Any text editor that supports syntax highlighting

*(Optional but **highly** recommended)*

The instructions below use `nano`, which is a tiny shell based editor that can be difficult to work with.

You should try [Visual Studio Code](https://code.visualstudio.com/), which is a free and fully featured text editor that allows you to [remotely edit files over SSH](https://code.visualstudio.com/docs/remote/ssh) which is very handy when editing files on your VPS.

# Installing CRCON

## 1. Download CRCON

1. Get the CRCON files from the [official repository](https://github.com/MarechJ/hll_rcon_tool/)

```shell
git clone https://github.com/MarechJ/hll_rcon_tool.git
```

2. Enter the CRCON folder

```shell
cd hll_rcon_tool
```

## 2. Create Configuration file (`.env`)

Now, you're going to create and edit an .env file, in which you'll tell CRCON how to connect to your HLL game server(s).  
Here we'll use "nano", a simple text editor that runs in text mode.  
> [!TIP]
> You can use any other distant files management tool you're used to.  
> We recommend [Visual Studio Code](https://code.visualstudio.com/)

1. Install `nano`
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

#### 1. CRCON Database Passwrd (HLL_DB_PASSWORD)
```
HLL_DB_PASSWORD=anythingwithoutanyspace
```

* (No need to remember/note it : you'll never have to enter it anywhere)
* Check the comments in the `.env` for restriction characters such as `%`.

> [!WARNING] 
> Do not change this password after CRCON has been started at least one time : your database would not be accessible.

#### 2. CRCON API Secret (RCONWEB_API_SECRET)
```
RCONWEB_API_SECRET=anythingwithoutanyspaceordollarsign
```

* Enter a long string that will be used to scramble users passwords.
* You may want to back this up separately : if you lose it, all of your admin accounts will be invalidated and need their passwords reset.

> [!WARNING]
> Do NOT change this password after CRCON has been started at least one time : existing passwords would be invalidated.

#### 3. Hell Let Loose Server RCON IP (HLL_HOST)

```
HLL_HOST=123.123.123.123
```

* The Hell Let Loose RCON IP will be provided by your game server provider.
* This *may* be NOT the same as the game server's IP

#### 4. Hell Let Loose Server RCON Port (HLL_PORT)

```
HLL_PORT=12345
```

* The Hell Let Loose RCON port will be provided by your game server provider.
* This is NOT the same as the game server port.

#### 5. Hell Let Loose Server RCON Password (HLL_PASSWORD)

```
HLL_PASSWORD=yourrconpassword
```

* The Hell Let Loose RCON password will be provided by your game server provider.

#### 6. Save File

Triple-check there is no space before/after the `=` signs, nor in the values you've set.

If you're using `nano`:
- save the changes with `Ctrl`+`o` (press the `[Enter]`key to validate)  
- exit nano with `Ctrl`+`x`

#### Multiserver Configuration (optional)
You can configure up to 10 game servers with CRCON, you will see repeats of the following in the `.env` file:

```
#########################################################################################
###                                     SERVER 2                                      ###
#########################################################################################
```

Configure each game server you want to setup (server 1, server 2, etc. repeating the steps above for the 2nd/3rd/... server as necessary)

## 3. Create a Docker compose file

`docker compose` commands need a special file to know what to do.
This file will be created from a template.
If you intend to manage more than one HLL game server, you'll have to modify it to fit your needs.

The docker-templates/ folder contains two example templates :
- `one-server.yaml` for a single game server ;
- `ten-servers.yaml` for up to 10 game servers.

> [!WARNING] 
> Do not edit these files.

### 1. If you want to manage a single game server

Make a copy of the `one-server.yaml` compose template :

```shell
cp docker-templates/one-server.yaml compose.yaml
```

That's it : go to [5. Run CRCON for the first time !](#5-run-crcon-for-the-first-time)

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

ie : for 3 game servers :
```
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
> Do not think it's over yet, as we now have to configure CRCON's users and secure the default admin account.

> [!NOTE] 
> Launch process will display a *lot* of scrolling text. Don't panic, as you do not have to read/do anything.

Enter these commands :

### Linux

```shell
docker compose up -d --remove-orphans
```

### Windows

```shell
docker volume create redis_data  
docker volume create postgres_data  
docker compose up -d --remove-orphans
```

If everything went well, you will see output similar to (this is an example for a single game server and edited to fit) :  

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

If any of the containers report an `Error` status, and/or if you see messages about `Unhealthy` services, something is misconfigured.  
First thing to check :  

- one game server :  
  - double check all the values in `.env`  
  - ensure you created `compose.yaml` from `docker-templates/one-server.yaml` (not `docker-templates/ten-servers.yaml`).  
- more than 1 game server :  
  - double check all the values in `.env`  
  - you may have extra servers in `compose.yaml` that aren't configured in `.env`.

## 5. Log into CRCON user interface

The CRCON user interface can be reached from all over the world, in any web browser.  
For example (replace `123.123.123.123` with your VPS IP) :  
* Reach ***Server 1*** with: `http://123.123.123.123:8010/` 
* Reach ***Server 2*** with: `http://123.123.123.123:8011/` 
* Reach ***Server 3*** with: `http://123.123.123.123:8012/`

Click on **LOGIN**, in the top menu, the default credentials are `admin`/`admin`

## 6. CSRF Setup (Required)
Due to inner security checks, we need to declare the VPS IP/port as "secure" to be able to enter the users management tool or you will see `CSRF` errors.

1. In the `SETTINGS` menu, click on `CRCON settings` submenu or directly get to http://123.123.123.123:8010/#/settings/rcon-server  
    * You'll see a large editable textarea.  
    * The strange code in it is a config text, formatted in JSON.  
2. Modify the `server_url` line to enter your CRCON URL (ie : `http://123.123.123.123:8010/`).  
    * You must have quotation marks `"` around the url, and a comma `,` as the final character on the line.  
    ```json
    "server_url": "http://123.123.123.123:8010/",
    ```
3. Click on the **SAVE** link, below the textarea  
    * A green confirmation flag should pop in top-right corner of the window)  
    * If a yellow or red flag pops in, you have a syntax error : watch the example above to get it right.

## 7. Restart CRCON

Yes. Restart it. This may sound strange, but it is mandatory :  
to be taken in account, the `server_url` value you've just set has to be read during the CRCON Docker containers start.
```shell
docker compose down
docker compose up -d --remove-orphans
```

## 8. Secure CRCON Admin Account

The CRCON admin interface can be reached from all over the world, in any web browser.  
For example (replace `123.123.123.123` with your VPS IP) :  
* Reach ***Server 1*** with: `http://123.123.123.123:8010/admin`
* Reach ***Server 2*** with: `http://123.123.123.123:8011/admin`
* Reach ***Server 3*** with: `http://123.123.123.123:8012/admin`

> [!NOTE]
> You should be already logged in. If not, the credentials are still `admin`/`admin`.

### 2. Change default admin's password

You **MUST** change the admin's default credentials, as they are insanely insecure.

- click on the page title (`Django administration`) to get back to the main page.  
*(This is the same as going to <http://123.123.123.123:8010/admin>)* ;  
- click on `Users`, then on `admin` ;  
- Change the admin's default password ;  
- Click on the `SAVE` button

> [!TIP]
> You also can disable admin's account by unchecking the `Active` status.  
> First make sure there's another user having `Superuser status` and `staff status` activated.

You can create as many users as you need, giving them specific roles and permissions.  
- "Superusers" are the only ones who can manage users  
- "Staff" have ALL the usual permissions

## 9. Basic configuration is over !

Yes ! You did it ! You now have a fully working and secured CRCON ! Congratulations !

Take your time to explore all the menus.  
You'll find a lot of things to customize.  

Most of the settings are described/explained on their own page and in this Wiki.  
There is a lot of questions/answers about them on Discord, too.

If you have any question (or just want to come and say hi), feel free to join us on Discord.

Have fun !