🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Update or downgrade](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Update-or-downgrade)
***

## Update

> [!CAUTION]
> Sometimes, update instructions vary from standard.  
> Join the CRCON Discord and follow the [announcements](https://discord.com/channels/685692524442026020/693632529025990676) channel.  
>  
> If you are updating from an legacy (older) version, you should review the announcements in order and make any non-standard changes in order.

### Normal (most) updates

- Pull the changes from github

  ```shell
  git fetch --tags
  ```

- Check out a tagged release

  You'll find the current version numbers to use in the `git checkout` command on the Releases [Tags](https://github.com/MarechJ/hll_rcon_tool/tags) page  
  ```shell
  git checkout v11.1.0
  ```
> [!NOTE]
> If you get `git` error messages, you have to resolve them to be allowed to upgrade.
> (Unless you have been changing files, this should never happen).  
> 
> See this [Common issues question](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Common-issues-and-their-solutions#i-cant-update-crcon--i-get-an-error-when-i-enter-the-git-checkout-command).  
>  ie, to restore the `rcon/hooks.py` file to its original version, use these commands :
>  ```git restore rcon/hooks.py```

- Get the newest Docker images

  ```shell
  docker compose pull
  ```

- Restart your containers

  ```shell
  docker compose up -d --remove-orphans
  ```

You also can download the [latest zip release](https://github.com/MarechJ/hll_rcon_tool/releases/latest) and install it manually (NOT recommended)

## Downgrade (in case of issue) to a previous version

### 1. Check the available versions numbers :
- on Docker hub : <https://hub.docker.com/r/cericmathey/hll_rcon_tool/tags>  
- on Github's Releases Tags page <https://github.com/MarechJ/hll_rcon_tool/tags>

### 2. Edit your `.env` file and change `TAGGED_VERSION` from `latest` to a specific tagged release  
(it **must** match the release tag you've find either on Docker hub or Github):

```Dotenv
TAGGED_VERSION=v11.1.0
```

### 3. Restart

```shell
docker compose pull
docker compose up -d --remove-orphans
```