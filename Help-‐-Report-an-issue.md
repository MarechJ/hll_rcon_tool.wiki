🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Help / [Report an issue](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Report-an-issue)
***

## Please respect peoples time and energy and at least attempt to solve your problem by searching Google / Discord / this Wiki first
- Did you have a look at [Common issues and their solutions](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Common-issues-and-their-solutions) ?

> [!WARNING]
> Please refrain to contact people in private messages :  
>  - this person may not be available
>  - getting an answer to your question on a public channel may help other users in the future

- A ***lot*** of usual CRCON related questions have already found an answer on the CRCON's Discord.
- Most commands/error messages can be Googled.
- Only ask for help on the [tech-support channel](https://discord.com/channels/685692524442026020/685695097349734469) if you didn't find any relevant information on Google / Discord / this Wiki.

### When you're requesting support, it's important to provide relevant details

> [!TIP]  
> You can use a [third-party tool](https://github.com/ElGuillermo/HLL_CRCON_diagnose) to gather all these technical infos

> [!NOTE]  
> You can share data using a paste bin such as https://privatebin.net/

- Your machine specs (CPU, RAM, storage)
- Your operating system (Windows, Linux, etc) details
- CRCON install method (either `git clone` or zip)
- `.env` file  
  ⚠️ this one contains some private data, as passwords : only share it with a person you fully trust
- `compose.yaml` file
- `docker ps` command output
- `git status` command output
- Docker logs :
  - either all containers logs : `docker compose logs -n 200`
  - either a single container log : `docker logs hllrcon-frontend_1-1 -n 200`
- Relevant log files (in `logs/`)

### Try to explain what is the issue, giving details about the way to reproduce it.