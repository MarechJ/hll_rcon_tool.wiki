🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Getting Started / [Requirements](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Requirements)
***

## Menu
- [Minimum skills](#minimum-skills)
- [Install it on a VPS, not on your home PC](#install-it-on-a-vps-not-on-your-home-pc)
- [Hardware](#hardware-requirements)  
- [Software](#software-requirements)  
  - (optional) [git](#1-git)  
  - [Docker Engine](#2-docker-engine)  
  - [Compose plugin for Docker](#3-compose-plugin-for-docker)
  - (optional) [Any text editor that supports syntax highlighting](#4-any-text-editor-that-supports-syntax-highlighting)

***

## Minimum skills

*"I don't know anything about VPS, Linux, console commands, coding and such..."*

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

| Game servers | CPU (threads) | RAM (GB) | Storage (GB) |
| --- | --- | --- | --- |
| 1 | min : 2<br />**reco : 4** | min : 6<br />**reco : 8** | min : 50 |
| 2 | min : 4<br />**reco : 6** | min : 8<br />**reco : 10** | min : 70 |
| +1 | +2 | +2 | +20 |
| 5 | 12 | 16 | 150 |

(for a single game server managed in CRCON)  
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

***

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
>  
> Some Ubuntu Linux distributions disable the "root" user and `/root` folder by default.  
> In these, your default user is "ubuntu", using `/home/ubuntu` as default folder.  
>  
> As "ubuntu" isn't "root", you'll have to grant him "root"'s permissions using the `sudo`command :  
> Example : `sudo <command> <options> <arguments>`  
> Example (restarting Docker containers) : `sudo docker compose up -d --remove-orphans`  
>  
> See [this page](https://documentation.ubuntu.com/server/how-to/security/user-management/)'s instructions if you want to enable "root" on Ubuntu.  

This example is using Windows's Powershell :  
To connect to the VPS, enter this command (replace `123.123.123.123` with your VPS IP).  
```
ssh root@123.123.123.123
```
You'll get a password prompt.  
Enter the "root" user's password (it won't display for security reasons), then press the [Enter] key.

***

### 1. git

(optional but highly recommended)  
Website : <https://git-scm.com/>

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
> This is not the same as the standalone tool named `docker-compose`.  
> `docker-compose` has been deprecated in july 2023.  
> **Errors WILL occur** if you try to use it.
  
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

(optional but highly recommended)

> [!TIP]
> The instructions given in the [Installation guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation) use `nano`, which is a tiny shell based editor that can be difficult to work with.  
> 
> You should try [Visual Studio Code](https://code.visualstudio.com/), which is a free and fully featured text editor  
> that allows you to [remotely edit files over SSH](https://code.visualstudio.com/docs/remote/ssh) which is very handy when editing files on your VPS.