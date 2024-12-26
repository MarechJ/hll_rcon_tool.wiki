🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Others / [RCON Game Server Connection](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-RCON-Game-Server-Connection)
***

The number of concurrent connections to the game server CRCON will open for each worker you've set in your `.env` file (NB_API_WORKERS).

This affects things like the game view that uses multiple connections to pull information faster so it's less likely to be out of date.

Unless you're having issues that would be fixed by a reduced pool size (for instance, connections being refused/timed out by your Game Server Provider, GSP), you should leave these values at default.

10-20 is a good range, but if you reduce it below ~4, you should not use [Team](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-main-interface-%E2%80%90-Views-%E2%80%90-Team) view, automods, etc, as it will be very delayed.

> Note  
The higher the number, the longer it will take for the CRCON backend to start.

This must be an integer 1 <= x <= 100

# Examples
```json
{
  "thread_pool_size": 20,
  "max_open": 20,
  "max_idle": 20
}
```