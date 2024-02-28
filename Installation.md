# Table of Contents
- [Installation Requirements](#installation-requirements)
  * [Hardware requirements](#hardware-requirements)
    + [CPU and Memory](#cpu-and-memory)
    + [Disk Space](#disk-space)
    + [VPS Cost](#vps-cost)
  * [Software requirements](#software-requirements)
  * [Install on a VPS, not on your home PC](#install-on-a-vps--not-on-your-home-pc)
- [Installation Steps](#installation-steps)
  * [1. Get the sources](#1-get-the-sources)
  * [2. Set your server informations. Edit the `.env` file and fill in the blanks (for all your servers) like so:](#2-set-your-server-informations-edit-the--env--file-and-fill-in-the-blanks--for-all-your-servers--like-so-)
  * [3. RUN it!](#3-run-it-)
    + [Linux](#linux)
    + [Windows](#windows)
    + [Raspberry-Pi (32-bits) or any ARM32v7](#raspberry-pi--32-bits--or-any-arm32v7)
    + [Raspberry-Pi (64-bits) or any ARM64v8](#raspberry-pi--64-bits--or-any-arm64v8)
  * [4. CHANGE YOUR ADMIN PASSWORD](#4-change-your-admin-password)

# Installation Requirements

* Having some basic shell (command prompt) skills. Feel free to ask for help on the [Discord](https://discord.gg/hZx6gn3)
* Having a dedicated server such as a VPS - This app is meant to run 24/7 (it's a website with attached services)

## Hardware requirements
### CPU and Memory
* Processor: x86 
* Minimum: 2 CPU cores and 6GB of RAM.
* Recommended: 4 CPU cores and 8GB of RAM.

If you use any CPU architecture other than x86/amd64 you have to build your own Docker images.

You can run on as little as 3GB of memory it's better to pad it a little bit. The more game servers you use within a CRCON install, the more RAM/CPU/storage you'll utilize. It might not be easy to increase the amount of memory on your VPS. However, most providers will provide upgrades that increase the CPU and Memory of your VPS instance, and it only requires a restart.

### Disk Space
Regarding drive space, the CRCON database of a game server where 95+ players connect for 10 hours per day may grow up to 20 GB in a year.
* 50 GB of storage.

### VPS Cost
You can get A VPS for around ~$5-10/month, here are such providers.

* Contabo
* Digital Ocean
* Racknerd
* Vultr

You can also check https://lowendbox.com/ for deals.

## Software requirements
* Linux OS (Ubuntu and Debian preferred)
* Docker

You can run Docker anywhere. However, Linux is preferred and will be easier to provide community support. Windows or any other operating system will work but community support on Discord or Github will be limited unless someone is running the same configuration and willing to provide support.

* [git](https://git-scm.com/downloads) - Optional
  * If you don't use git, you'll have to manually download and install the releases in .zip format,
and you won't be able to update your CRCON as easily as with git)
* [Docker Engine (Community)](https://docs.docker.com/engine/install/)
  * You can also use Docker Desktop, but you may have issues with nested virtualization, depending on your computer/server/VPS.
* [Docker Compose](https://docs.docker.com/compose/install/)
  * Note: `docker-compose` was a standalone tool that is now integrated into docker directly as `docker compose`
  * This README and release announcements will show 'docker compose' examples.
  * We can't/won't guarantee that future releases will work appropriately with docker-compose
  * [@jordantrizz](https://github.com/jordantrizz) will be supporting this.


## Install on a VPS, not on your home PC
CRCON is a website and is designed to run permanently (24/7) and be accessible on the Internet since your players (public stats) and admin accounts will connect to it.

This allows you to maintain a separation between admin accounts and the game server and provides a centralized database for both game server data (logs, etc.) and admin actions

You do not need to share the game server RCON password (and should avoid doing so unless you have a good reason or people can skip audit logs)
Admin actions are recorded/logged
Because of this, it is much easier to rent a cheap VPS and run it there than to try to install it on a home computer, ensure that connections are forwarded properly and that it is always on/available.

Your users also don't need to install any software, they simply log into the website.

If you decide to install it on a home computer, keep in mind you'll have to :

run your computer 24/7
hope you like noisy fans, hardware maintenance and electricity bills ;
open your home internet access and let people connect to your computer.
This requires network management knowledge and could lead to security risks.

# Installation Steps
## 1. Get the sources

    git clone https://github.com/MarechJ/hll_rcon_tool.git
    cd hll_rcon_tool

If you don't have git you can also download the [latest zip release](https://github.com/MarechJ/hll_rcon_tool/releases/latest), however it's much less practical for updating.

*Note:* If you have several servers, clone it multiple times in different directories like below (if you'd like your servers to share a DB for Blacklists contact us on discord)

    git clone https://github.com/MarechJ/hll_rcon_tool.git hll_rcon_tool_server_number_2
    cd hll_rcon_tool_server_number_2


__From here all the commands assume that you are at the root of the repo you just cloned__


## 2. Set your server informations. Edit the `.env` file and fill in the blanks (for all your servers) like so:

Note if you don't see the `.env` file you need to activate the show hidden files option on windows. On linux don't forget the `-a`: `ls -a`

    # Ip address of the game server
    HLL_HOST=22.33.44.55
    # Rcon port (not the query one!)
    HLL_PORT=20310
    # Your rcon password (the one you use with your current Rcon)
    HLL_PASSWORD=mypassword
    # Choose a password for your Database (you probably won't need it)
    HLL_DB_PASSWORD=mydatabasepassword

    # The two below are the username and password that will be required to access the ronc website. 
    # I recommend using a different password that the RCON one
    # If you want to change it later, just change it here then run the command to start the app
    RCONWEB_USERNAME=myteam
    RCONWEB_PASSWORD=mynewpassword
 
    # If you want all (important) actions to be sent to one of you discord channel, add the full webhook url below
    DISCORD_WEBHOOK_AUDIT_LOG=https://discordapp.com/api/webhooks/71...515/qRfJCT...Q5T

    # If you have multiple servers, also change these lines (each server must have a different port, just increment the number)
    RCONWEB_PORT=8011
    HLL_DB_HOST_PORT=5433
    HLL_REDIS_HOST_PORT=6380


*Note for power users:*

You could also just export the variables in your terminal before running the docker-compose commands
OR edit the `docker-compose.yml` and replace the `${variable}` directly in there, however you might have a conflict next time you update the sources.
Alternatively you can also specify them in the command line. [More details](https://docs.docker.com/compose/environment-variables/#set-environment-variables-with-docker-compose-run)

## 3. RUN it!

### Linux

    docker-compose up -d 

### Windows

    docker volume create redis_data
    docker volume create postgres_data
    docker-compose -f docker-compose.yml -f docker-compose.windows.yml up -d 

### Raspberry-Pi (32-bits) or any ARM32v7

    docker-compose -f docker-compose.yml -f docker-compose.arm32v7.yml build
    docker-compose -f docker-compose.yml -f docker-compose.arm32v7.yml  up -d 

### Raspberry-Pi (64-bits) or any ARM64v8

    docker-compose -f docker-compose.yml -f docker-compose.arm64v8.yml build
    docker-compose -f docker-compose.yml -f docker-compose.arm64v8.yml  up -d 


The web application will be available on `<your server ip>:$RCONWEB_PORT` (you can use http://localhost:8010 if you test from the machine where it is installed)

*Note:* If you are running it on Windows prior to 10 docker runs in a virtual machine, so you have to [find the IP](https://devilbox.readthedocs.io/en/latest/howto/docker-toolbox/find-docker-toolbox-ip-address.html) of that VM.


## 4. CHANGE YOUR ADMIN PASSWORD

Using you browser go to `<your server ip>:$RCONWEB_PORT/admin` (8010 is default port) and login with user: `admin` password: `admin`

* **IMPORTANT:** You MUST change your password: http://prntscr.com/u3t2ms
* Start adding your users: http://prntscr.com/u3t2u4
* Ensure to specify their SteamID, as it will be used in upcoming features: http://prntscr.com/u3t2yq
* Once the user is created you'll end up on that page: http://prntscr.com/u3t3to  
*Note:* I recommend NOT CHANGING ANYTHING except for a select few of your most trusted staff members you can tick the `Superuser status`.
* To change the a user password: select the user from the users list, then use the form: http://prntscr.com/u3ytzi



__Please note__ that users won't be able to change their password by themselves unless you tick the `staff status` so that they can access this admin page. It is NOT RECOMMENDED as special permissions on admin models will not be maintained in future versions (just manage password for them). 


__Please note__ that the "onlineadmins" variable in the (auto) broadcast is broken due to accounts. It will be fixed and improved later.

You're done, __ENJOY!__