### To Update to the Latest Version:

#### In case it states local changes to the `.env` would be overridden when you git pull:

    git stash && git pull

Then either: `git stash apply` edit to remove the conflict then `git reset .env`
Or just fill the `.env` manually again.
Then run the docker-compose commands.
This won't happen for every updates.


#### Linux

    git pull
    docker-compose pull && docker-compose up -d


#### Windows

    git pull 
    docker-compose pull && docker-compose -f docker-compose.yml -f docker-compose.windows.yml up -d 

#### Raspberry-Pi (32-bits) or any ARM32v7

    git pull 
    docker-compose -f docker-compose.yml -f docker-compose.arm32v7.yml build
    docker-compose -f docker-compose.yml -f docker-compose.arm32v7.yml  up -d 

#### Raspberry-Pi (64-bits) or any ARM64v8

    git pull 
    docker-compose -f docker-compose.yml -f docker-compose.arm64v8.yml build
    docker-compose -f docker-compose.yml -f docker-compose.arm64v8.yml  up -d 

Or download the [latest zip release](https://github.com/MarechJ/hll_rcon_tool/releases/latest)

*Note:* It is important you get the sources each time, or at least the docker-compose files, as new dependencies may be introduced.

***

### To Downgrade to a Previous Version (in case of issue):

Check the available versions numbers on docker hub (or GitHub releases):
https://hub.docker.com/r/maresh/hll_rcon/tags
https://github.com/MarechJ/hll_rcon_tool/releases

Edit `docker-compose.yml` and change all the images from:

    image: maresh/hll_rcon:latest
    ...
    image: maresh/hll_rcon_frontend:latest

To the desired version (here we use v1.9):

    image: maresh/hll_rcon:v1.9
    ...
    image: maresh/hll_rcon_frontend:v1.9
