🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Others / [Scorebot
***](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Scorebot)

Scorebot is a CRCON's plugin that displays game stats in a dedicated Discord channel.

CRCON doesn't need Scorebot to work.

If you want to enable it, you have to configure your CRCON's urls and a Discord webhook in the dedicated `Scorebot` settings page.

If you dont know how to create a Dicord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Discord-Integration#creating-a-webhook).

Mandatory settings are :  
- `author_name_text` : that will be the title displayed on the Discord embed.
```json
"author_name_text": "Our server's current game stats",
```
- `base_api_url` : that is the url you use to connect to CRCON's user interface.  
If you only manage one game server (and didn't change the default ports values in the `hll_rcon_tool/.env` file), it should be like this :  
```json
"base_api_url": "http://123.123.123.123:8010/",
```
- `base_scoreboard_url` : same as the previous one, but the port is the one that is used for public access.  
If you only manage one game server (and didn't change the default ports values in the `hll_rcon_tool/.env` file), it should be like this :  
```json
"base_scoreboard_url": "http://123.123.123.123:7010/",
```
- `webhook_urls` : either one or several Discord webhooks that will display the game stats.  
It should look like this :  
```json
  "webhook_urls": [
    "https://discord.com/api/webhooks/..."
  ]
```
See [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Discord-Integration#create-a-webhook) to learn how to create a webhook.