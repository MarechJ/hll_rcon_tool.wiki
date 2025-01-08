🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Troubleshooting & Help / Need help ? / [Report an issue](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Report-an-issue)
***

## Please respect peoples time and energy and at least attempt to solve your problem by searching this Wiki / CRCON's Discord / Google first

- Did you have a look at [Common issues and their solutions](https://github.com/MarechJ/hll_rcon_tool/wiki/Troubleshooting-&-Help-%E2%80%90-Need-help-%3F-%E2%80%90-Common-issues-and-their-solutions) ?
- Did you search for this issue in CRCON's Discord (its link is on the [Home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) page) ?
- Did you search for this issue in Google ?

***

If you didn't find any relevant information, ask for help on the [tech-support channel](https://discord.com/channels/685692524442026020/685695097349734469).

> [!IMPORTANT]  
> Please refrain to contact people in private messages :  
> - this person may not be available  
> - getting an answer to your question on a public channel may help other users in the future

### Try to explain what is the issue, giving details about the way to reproduce it.

When you're requesting support, it's important to provide relevant details.  
Have these informations handy :

- Your machine specs (CPU, RAM, storage)
- Your operating system (Windows, Linux, etc) details
- CRCON install method (either `git clone` or zip)
- `.env` file  
  ⚠️ this one contains some private data, as passwords :  
  only share it with a person you fully trust, or delete the passwords before sharing.
- `compose.yaml` file
- `docker ps` command output
- `git status` command output
- Docker logs :
  - either all containers logs :  
    `docker compose logs -n 200` command output  
    ⚠️ this one contains some private data, as passwords :  
    only share it with a person you fully trust, or delete the passwords before sharing.
  - either a single container log :  
    `docker compose logs backend_1 --tail 200`  
    `docker compose logs frontend_1 --tail 200`  
    `docker compose logs maintenance --tail 200`  
    ⚠️ this one contains some private data, as passwords :  
    only share it with a person you fully trust, or delete the passwords before sharing.
    `docker compose logs postgres --tail 200`  
    ⚠️ this one contains some private data, as passwords :  
    only share it with a person you fully trust, or delete the passwords before sharing.
    `docker compose logs redis --tail 200`  
    `docker compose logs supervisor_1 --tail 200`  
- Any relevant log files (in `logs/`)

> [!NOTE]  
> You can share files and logs using a paste bin such as https://privatebin.net/

> [!TIP]  
> You can use a [third-party tool](https://github.com/ElGuillermo/HLL_CRCON_diagnose) to automatically gather all these technical infos.