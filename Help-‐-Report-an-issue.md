🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Help / [Report an issue](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Report-an-issue)
***

### Reminder
## Please respect peoples time and energy and at least attempt to solve your problem by using Google/Discord/this Wiki first
- Most commands/error messages can be Googled.
- A *lot* of usual CRCON related questions have already found an answer on the CRCON's Discord.
- Please refrain to contact people in private messages :  
  - this person may not be available
  - asking your question on a public channel may help other users in the future
- Only ask for help on the [tech-support channel](https://discord.com/channels/685692524442026020/685695097349734469) if you didn't find any relevant information on Google/Discord/this Wiki.

### When you request support, it's important to provide relevant details

> [!TIP]  
> You can use a [third-party tool](https://github.com/ElGuillermo/HLL_CRCON_diagnose) to gather all these infos

> [!NOTE]  
> You can share data using a paste bin such as https://privatebin.net/

- Your machine specs (CPU, RAM, Storage)
- Your operating system (Windows, Linux, etc)
- CRCON install method (either `git clone` or zip)
- `.env` file (warning : this one contains some private data, as passwords, only shere it with a person you fully trust)
- `compose.yaml` file
- Run ```docker ps```, copy and paste to https://privatebin.net/
- Docker logs - You can get the docker logs multiple ways.
  - Get all container logs ```docker compose logs -n 200```
  - Get a single container log ```docker logs hllrcon-frontend_1-1 -n 200```

Try to explain what is the issue, giving details about the way to reproduce it.