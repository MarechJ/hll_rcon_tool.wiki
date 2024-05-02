# Table of Contents

- [Table of Contents](#table-of-contents)
- [Previous Installation Page](#previous-installation-page)
- [Installation Requirements](#installation-requirements)
  - [Hardware requirements](#hardware-requirements)
    - [CPU and Memory](#cpu-and-memory)
    - [Disk Space](#disk-space)
  - [Software requirements](#software-requirements)
    - [Operating System](#operating-system)
      - [Linux (Preferred)](#linux-preferred)
      - [Windows and Other OS](#windows-and-other-os)
    - [Software Packages](#software-packages)
  - [Server Requirements](#server-requirements)
    - [Why you shouldn't install it on a home computer](#why-you-shouldnt-install-it-on-a-home-computer)
    - [Hosting a CRCON Server](#hosting-a-crcon-server)
  - [Recommened Server Providers (VPS, Cloud, Baremetal)](#recommened-server-providers-vps-cloud-baremetal)
    - [Cloud](#cloud)
    - [VPS](#vps)
    - [Baremetal](#baremetal)
- [Installing CRCON](#installing-crcon)
  - [Notes Before Proceeding](#notes-before-proceeding)
  - [1. Login to your Server via SSH](#1-login-to-your-server-via-ssh)
    - [Suggested SSH Clients](#suggested-ssh-clients)
    - [Root Access](#root-access)
  - [2. Download CRCON](#2-download-crcon)
  - [3. Create Configuration file (.env)](#3-create-configuration-file-env)
    - [Using SCP](#using-scp)
    - [Using a Terminal Text Editor](#using-a-terminal-text-editor)
    - [Edit Configuration Options](#edit-configuration-options)
      - [1. CRCON Database Password (HLL\_DB\_PASSWORD)](#1-crcon-database-passwrd-hll_db_password)
      - [2. CRCON API Secret (RCONWEB\_API\_SECRET)](#2-crcon-api-secret-rconweb_api_secret)
      - [3. Hell Let Loose Server RCON IP (HLL\_HOST)](#3-hell-let-loose-server-rcon-ip-hll_host)
      - [4. Hell Let Loose Server RCON Port (HLL\_PORT)](#4-hell-let-loose-server-rcon-port-hll_port)
      - [5. Hell Let Loose Server RCON Password (HLL\_PASSWORD)](#5-hell-let-loose-server-rcon-password-hll_password)
      - [6. Save File](#6-save-file)
      - [Multiserver Configuration (Optional)](#multiserver-configuration-optional)
  - [4. Create a Docker compose file](#4-create-a-docker-compose-file)
  - [5. Run CRCON for the first time !](#5-run-crcon-for-the-first-time-)
    - [Linux on x86 :](#linux-on-x86-)
    - [Windows on x86 :](#windows-on-x86-)
    - [Raspberry-Pi (32 bits) or any ARM32v7 :](#raspberry-pi-32-bits-or-any-arm32v7-)
    - [Raspberry-Pi (64 bits) or any ARM64v8 :](#raspberry-pi-64-bits-or-any-arm64v8-)
  - [6. Login to the CRCON User and Admin](#6-login-to-the-crcon-user-and-admin)
    - [User Login](#user-login)
    - [Admin Login](#admin-login)
  - [7. CSRF Setup (Required)](#7-csrf-setup-required)
  - [8. Restart CRCON](#8-restart-crcon)
  - [9. Secure CRCON Admin Account](#9-secure-crcon-admin-account)
    - [1. Login to the CRCON admin interface](#1-login-to-the-crcon-admin-interface)
    - [2. Change default admin's password](#2-change-default-admins-password)
  - [10. Basic configuration is over !](#10-basic-configuration-is-over-)

# Previous installation page

Just for reference [Installation-Old](https://github.com/MarechJ/hll_rcon_tool/wiki/Installation-Old)

# Installation requirements

* Having some basic shell (command prompt) skills. Feel free to ask for help on the [Discord](https://discord.gg/hZx6gn3)
* Having a dedicated server such as a VPS - This app is meant to run 24/7 (it's a website with attached services)

## Hardware requirements

### CPU and Memory

* Processor : x86-64 (AMD64) or ARM64
* Minimum : 2 CPU cores and 6GB of RAM.
* Recommended : 4 CPU cores and 8GB of RAM.

If you use any other CPU architecture (ie : ARM32), you'll have to build your own Docker images.

You can run on as little as 3.x GB of RAM, but it's better to pad it a little bit. The more game servers you use within a CRCON install, the more RAM/CPU/storage you'll utilize. It might not be easy to increase the amount of RAM on your VPS. However, most providers will provide upgrades that increase the CPU and RAM of your VPS instance, and it only requires a restart.

### Disk Space

Regarding drive space, the CRCON database of a game server where 95+ players connect for 10 hours per day may grow up to 20 GB in a year.

* 50 GB of storage.

## Software requirements

### Operating system

You can run CRCON anywhere where Docker is available. However, using Linux is preferred. That will provide a better community support due to most users of CRCON running Linux.

#### Linux (preferred)

* Linux OS (Ubuntu and Debian preferred)
* Docker

#### Windows and other OSes

Windows or any other operating system being able to run Docker should work, but community support on Discord and Github will be limited unless someone is running the same configuration and willing to provide support.

### Software packages

The following software packages are required to run CRCON :

* [git](https://git-scm.com/downloads) - Optional
  * If you don't use git, you'll have to manually download and install the releases in .zip format,
and you won't be able to update your CRCON as easily as with git)
* [Docker Engine (Community)](https://docs.docker.com/engine/install/)
  * You can also use Docker Desktop, but you may have issues with nested virtualization, depending on your computer/server/VPS.
* [Docker Compose](https://docs.docker.com/compose/install/)
  * Caution : do not use `docker-compose`. Deprecated in july 2023, this standalone tool is now integrated into Docker directly as `docker compose`
  * This Wiki and release announcements will show `docker compose` examples.
  * [@jordantrizz](https://github.com/jordantrizz) can provide support.


## Server requirements

You should install CRCON on a server, either a VPS, cloud-based system or baremetal instance. It is not recommended to install CRCON on your home computer.

### Why you shouldn't install it on a home computer

If you decide to install it on a home computer, keep in mind you'll have to:

* Run your computer 24/7
* Hope you like noisy fans, hardware maintenance and electricity bills
* Open your home internet access and let people connect to your computer.
* This requires network management knowledge and could lead to security risks.

### Hosting a CRCON Server

* CRCON is a website and database application designed to run permanently (24/7).
* CRCON needs to be accessiable by the internet to make the admin and public stats available.
* CRCON maintains a separation between admin accounts and the game server providing a centralized database for both game server data (logs, etc.) and admin actions (audits, etc.)
* CRCON removes the requirement to share the game server RCON password which should be avoided for many different reasons.
* CRCON admin actions are audited and logged and as such should be stored long term on a server that is always on and accessible.
* Your users also don't need to install any software, they simply log into the website.

## Recommended server providers (VPS, cloud, baremetal)

### Cloud

The following are cloud providers that offer a free tier, similar to a VPS but more complicated, and expensive when you move to a paid tier. They also have low resources, but still a good place to start.

* Google GCP
  * Free tier available
* Microsoft Azure
  * Free tier available
* Amazon AWS
  * Free tier available

> [!WARNING]
> These have not been tested with CRCON

### VPS

* Hetzner
* Contabo
* Digital Ocean
* Racknerd
* Vultr

### Baremetal

* OVH
* Hetzner

You can also check https://lowendbox.com/ for deals. CRCON doesn't endorse any of these providers, but they are popular and have been used by the community.

# Installing CRCON

## Notes Before Proceeding

*"I don't know anything about console commands, coding and such ?"*

- Stay cool and follow the drill. It's a simple installation, many not-so-technical people managed to do it, so you probably can too :)

* Check the help section on the [Wiki](https://github.com/MarechJ/hll_rcon_tool/wiki)
  * [Hell Let Loose Server](https://github.com/MarechJ/hll_rcon_tool/wiki/HellLetLooseServer)
  * [CRCON FAQ](https://github.com/MarechJ/hll_rcon_tool/wiki/FAQ)
  * [Hell Let Loose FAQ](https://github.com/MarechJ/hll_rcon_tool/wiki/HellLetLooseFAQ)
  * [Troubleshooting](https://github.com/MarechJ/hll_rcon_tool/wiki/Troubleshooting)
  * [Submitting Issues](https://github.com/MarechJ/hll_rcon_tool/wiki/Submitting-Issues)
  * [Discord](https://discord.gg/hZx6gn3)

* Search Google, most commands/error messages can be Googled.
* Search Discord, a *lot* of usual questions already found an answer on the CRCON's Discord. 
* Ask for help on the [tech-support channel](https://discord.com/channels/685692524442026020/685695097349734469) if you can't find what you're searching for.

> [!TIP]
> Please respect peoples time and energy and at least attempt to solve your problem by using Google/other resources first.

## 1. Login to your VPS server via SSH
The following commands given below are meant to be entered in a Linux terminal using a shell such as bash.

Your server provider will give you login details with a username, password and IP address.

### Suggested SSH Clients

* [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/)
* [Terminus](https://terminusapp.com/) (Great mobile and snippets features)
* Windows Terminal + WSL (Advanced Setup on Windows 10/11)
* Terminal or iTerm2 for macOS

### Root Access

You will most likely need root access to install CRCON, you will either be provided root access from your provider or a local user such as `ubuntu` or `ec2user` that has `sudo` access.

> [!TIP] 
> If you don't have root access, you can use `sudo` to run commands as root or run `sudo su -` to become root.

## 2. Download CRCON

Enter these commands in the terminal (*press [Enter] to validate*) :

1. Download the CRCON files

```shell
git clone https://github.com/MarechJ/hll_rcon_tool.git
```

2. Change directory into the CRCON server folder

```shell
cd hll_rcon_tool
```

## 3. Create Configuration file (.env)

Now, you're going to create and edit an .env file, in which you'll tell CRCON how to connect to your HLL game server(s).  
Here we'll use nano, a simple text editor that runs in text mode.  
You can use any other tool you're used to, either local or getting the file from a SFTP connection.

> [!WARNING]
> Do not edit `default.env`  
> The file you're about to create must be named `.env` or Docker will not detect it.

### Using SCP
If you're not comfortable with a terminal text editor, then you can create the file using a text editor on your computer and upload it via SCP.

1. Download the [`default.env`](https://raw.githubusercontent.com/MarechJ/hll_rcon_tool/master/default.env) file from Github, or view it as raw (use the link above).
2. Upload via SCP on Windows using [Filezilla](https://filezilla-project.org) or [WinSCP](https://winscp.net/eng/index.php). For MacOS you can use [Cyberduck](https://cyberduck.io/) or `transmit`.

### Using a Terminal Text Editor

1. Install `nano` (this example), `vim`, `joe` or `emacs` if you don't have any text editor installed.

```shell
apt-get update && apt-get install nano
```

2. Copy the environnement config file template 'default.env' to '.env'

```shell
cp default.env .env
```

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
> Do not change it after CRCON has been started at least one time : your database would not be accessible.

#### 2. CRCON API Secret (RCONWEB_API_SECRET)
```
RCONWEB_API_SECRET=anythingwithoutanyspaceordollarsign
```

* Enter a long string that will be used to scramble users passwords.
* You may want to back this up separately, if you lose it all of your admin accounts will be invalidated and need their passwords reset.

> [!WARNING]
> Do NOT change it after CRCON has been started at least one time : existing passwords would be invalidated.

#### 3. Hell Let Loose Server RCON IP (HLL_HOST)

```
HLL_HOST=123.123.123.123
```

* The Hell Let Loose RCON IP address will be provided to you by our Game Server Provider.
* This may be NOT the same as the game server IP

#### 4. Hell Let Loose Server RCON Port (HLL_PORT)

```
HLL_PORT=12345
```

* The Hell Let Loose RCON port will be provided to you by our Game Server Provider.
* This is NOT the same as the game server port.

#### 5. Hell Let Loose Server RCON Password (HLL_PASSWORD)

```
HLL_PASSWORD=yourrconpassword
```

* The Hell Let Loose RCON password will be provided to you by our Game Server Provider.
* Triple-check there is **no space before/after the `=` signs, nor in the values you've set**.

#### 6. Save File
If you're using `nano`:
- save the changes with `Ctrl`+`o` (then type 'y' to validate)  
- exit nano with `Ctrl`+`x`

#### Multiserver Configuration (optional)
You can configure up to 10 game servers with CRCON, you will see repeats of the following in the `.env` file:

```
#########################################################################################
###                                     SERVER 2                                      ###
#########################################################################################
```

Configure each game server you want to setup (server 1, server 2, etc. repeating the steps above for the 2nd/3rd/... server as necessary)

## 4. Create a Docker compose file

`docker compose` commands need a special file to know what to do.
This file will be created from a template.
If you intend to manage more than one HLL game server, you'll have to modify it to fit your needs.

The docker-templates/ folder contains two example templates :
- `one-server.yaml` for a single game server ;
- `ten-servers.yaml` for up to 10 game servers.

Caution : do not edit these files.

### 1. If you want to manage a single game server

Make a copy of the `one-server.yaml` compose template :

```shell
cp docker-templates/one-server.yaml compose.yaml
```

That's it : go to [5. Run CRCON for the first time !](#5-run-crcon-for-the-first-time-)

### 2. If you want to manage 2 (or more) game servers

Make a copy of a compose template, then edit the newly created `compose.yaml` to fit your needs.

You can either :

- (easier) copy `ten-servers.yaml` and delete the parts about servers you don't need (see below).

```shell
cp docker-templates/ten-servers.yaml compose.yaml
```shell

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

## 5. Run CRCON for the first time

CRCON is now ready to start and connect to your HLL game server(s).

> [!WARNING]
> Do not think it's over yet, as we now have to configure CRCON's users and secure the default admin account.

> [!NOTE] 
> Launch process will display a *lot* of scrolling text. Don't panic, as you do not have to read/do anything.

Enter these commands in the terminal (*press [Enter] to validate*) :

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
❯ docker compose up -d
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
  - double check all the values in `.env` ;
  - ensure you created `compose.yaml` from `docker-templates/one-server.yaml` (not `docker-templates/ten-servers.yaml`).
- more than 1 game server :  
  - double check all the values in `.env` ;
  - you may have extra servers in `compose.yaml` that aren't configured in `.env`.

## 6. Login to the CRCON User and Admin

### User Login

The CRCON user interface can be reached from all over the world in any web browser. For example:

* Reach ***Server 1*** with: `http://123.123.123.123:8010/` 
* Reach ***Server 2*** with: `http://123.123.123.123:8011/` 
* Reach ***Server 3*** with: `http://123.123.123.123:8012/`

Replace `123.123.123.123` with your server (VPS) IP address.

Click on **LOGIN**, in the top menu, the default credentials are `admin`/`admin`

### Admin Login
Using the same URL as above, add `/admin` to the end of the URL. For example:

* Reach ***Server 1*** with: `http://123.123.123.123:8010/admin`
* Reach ***Server 2*** with: `http://123.123.123.123:8011/admin`
* Reach ***Server 3*** with: `http://123.123.123.123:8012/admin`

## 7. CSRF Setup (Required)
Due to inner security checks, we need to declare the VPS IP/port as "secure" to be able to enter the users management tool or you will see `CSRF` errors.

1. In the **SETTINGS** menu, click on **CRCON settings** submenu or directly get to http://123.123.123.123:8010/#/settings/rcon-server

    * You'll see a large editable textarea.  
    * The strange code in it is a config text, formatted in JSON.  

2. Modify the `server_url` line, entering your URL `http://123.123.123.123:8010` for example.  

    * You must have quotation marks `"` around the url, and a comma `,` as the final character on the line.
    * `"server_url": "http://yourVPSIP:8010/",`

3. Click on the **SAVE** link, below the textarea  
    * A green confirmation flag should pop in top-right corner of the window)
    * If a yellow or red flag pops in, you have a syntax error.

## 8. Restart CRCON

Yes. Restart it. This may sound strange, but it is mandatory :  
to be taken in account, the **server_url** value you've just set has to be declared during the CRCON Docker containers start.

## 9. Secure CRCON Admin Account
### 1. Login to the CRCON admin interface
Login to the CRCON admin interface at http://123.123.123.123:8010/admin the credentials should not be the default admin credentials, as they should have been changed during the installation process.

### 2. Change default admin's password

1. Click on `Users`, then on `admin`.
2. Change the default admin password  
* You also can disable admin's account by unchecking the "Active" status,  
* Just make sure there's another user having `Superuser status` and `staff status` activated)
3. Click on the **SAVE** button

## 10. Basic configuration is over !
Yes ! You did it ! You now have a fully working and secured CRCON ! Congratulations !

Take the time to explore all the menus and commands.

We know the UI isn't always intuitive and we would be glad if someone decide to help refreshing it ;)

You'll find a lot of things to customize in the "SETTINGS" menus.
(Most of the settings are described/explained on their own page).

If you have any question, do not hesitate to ask it on the CRCON Discord.

Have fun !