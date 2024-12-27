🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Help / [Report an issue](https://github.com/MarechJ/hll_rcon_tool/wiki/Help-%E2%80%90-Report-an-issue)
***

When you request support, it's important to provide relevant details.

> [!NOTE]  
> You can share this data using a paste bin such as https://privatebin.net/. You can set the expiry for privacy.

1. Your machine specs (CPUs, RAM, Storage)
1. Your Operating System (Windows, Linux, etc)
2. CRCON install method (either `git clone` or zip)
3. Copy and paste `compose.yaml` to https://privatebin.net/
4. Run ```docker ps```, copy and paste to https://privatebin.net/
5. Docker logs - You can get the docker logs multiple ways.
  * Get all container logs ```docker compose logs -n 200```
  * Get a single container log ```docker logs hllrcon-frontend_1-1 -n 200```