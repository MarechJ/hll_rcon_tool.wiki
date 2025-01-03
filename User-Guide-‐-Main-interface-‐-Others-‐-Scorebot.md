🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Others / [Scorebot](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Scorebot)
***

Scorebot is a CRCON's plugin that displays game stats in a dedicated Discord channel.

> [!NOTE]
> CRCON doesn't need Scorebot to work.

![image](https://github.com/user-attachments/assets/0c0c1cc2-4c89-4250-9f24-cb14d2a6a428)

If you want to enable it, there are 4 mandatory settings you have to configure :

1. `author_name_text` : that will be the title displayed on the Discord embed.
    ```json
    "author_name_text": "Our server's current game stats",
    ```

2. `base_api_url` : that is the url you use to connect to CRCON's user interface.  
If you only manage one game server (and didn't change the default ports values in the `hll_rcon_tool/.env` file), it should be like this :  
    ```json
    "base_api_url": "http://123.123.123.123:8010/",
    ```

3. `base_scoreboard_url` : same as the previous one, but the port is the one that is used for public access.  
If you only manage one game server (and didn't change the default ports values in the `hll_rcon_tool/.env` file), it should be like this :  
    ```json
    "base_scoreboard_url": "http://123.123.123.123:7010/",
    ```

4. `webhook_urls` : either one or several Discord webhooks that will display the game stats.  
It should look like this :  
    ```json
      "webhook_urls": [
        "https://discord.com/api/webhooks/..."
      ]
    ```
> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Discord-Integration#creating-a-webhook).