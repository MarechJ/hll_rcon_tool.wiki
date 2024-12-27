🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Help / [Report an issue](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Report-an-issue)
***

When you request support, it's important to provide relevant details.

> [!NOTE]  
> You can share data using a paste bin such as https://privatebin.net/

- Your machine specs (CPUs, RAM, Storage)
- Your Operating System (Windows, Linux, etc)
- CRCON install method (either `git clone` or zip)
- `.env` file (warning : this one contains some private data, as passwords, only shere it with a person you fully trust)
- `compose.yaml` file
- Run ```docker ps```, copy and paste to https://privatebin.net/
- Docker logs - You can get the docker logs multiple ways.
  - Get all container logs ```docker compose logs -n 200```
  - Get a single container log ```docker logs hllrcon-frontend_1-1 -n 200```

Try to explain what is the issue, giving details about the way to reproduce it.