## Discord Integration

The app is able to forward in-game chat messages and kill log into your
Discord server via Discord webhooks.

To enable Discord Integration features, custom values will be assigned in the `.env` file.
Read through the comments above the lines starting with `DISCORD_` in the `.env` file.
Comments are the lines starting with `#`.

    # A full Discord webhook URL to direct in-game chat to.
    DISCORD_CHAT_WEBHOOK=
    # Write "yes" to allow ingame chat to trigger mentions on your discord. This setting is global to all servers
    # Any other value than "yes" will disable it
    DISCORD_CHAT_WEBHOOK_ALLOW_MENTIONS=yes
    # Comma-separated list of trigger words. Case-insensitive.
    # Trigger words match whole words.
    # "this is a TeSt message" would match trigger word "test"
    # "this is a testmessage" would NOT match trigger word "test"
    # Example: DISCORD_PING_TRIGGER_WORDS=word1,word2,spam,eggs
    DISCORD_PING_TRIGGER_WORDS=
    # Comma-separated list of roles to ping when a trigger word is encountered.
    # Roles must be in the following format: <@&ROLE_ID>
    # Example: DISCORD_PING_TRIGGER_ROLES=<@&111117777888889999>,<@&111007766855882299>
    # See USERGUIDE.md for more information.
    DISCORD_PING_TRIGGER_ROLES=
    # A full Discord webhook URL to receive pings when trigger words are encountered.
    # If this is not set, DISCORD_CHAT_WEBHOOK is used for trigger words.
    DISCORD_PING_TRIGGER_WEBHOOK=
    # A full Discord webhook URL to receive updates on in-game kills.
    DISCORD_KILLS_WEBHOOK=
    # Send normal kill updates to DISCORD_KILLS_WEBHOOK.
    # Any other value than "yes" will disable it.
    DISCORD_SEND_KILL_UPDATES=
    # Send team kill updates to DISCORD_KILLS_WEBHOOK.
    # Any other value than "yes" will disable it.
    DISCORD_SEND_TEAM_KILL_UPDATES=yes

#### Creating a webhook.

1. Navigate to the channel settings.

    ![editing channel settings](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/userguide_discord_edit_channel.png)

2. Create a webhook.

    ![creating a webhook](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/userguide_discord_create_webhook.png)
    
3. Copy webhook URL.

    ![copying webhook url](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/userguide_discord_copy_webhook_url.png)

#### Finding role IDs.

1. Enable Developer Mode in Discord User Setting.

    ![advanced mode](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/userguide_discord_advanced_mode.png)
    
2. Copy desired role ID(s).

    ![copying role ID](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/userguide_discord_get_copy_role_id.png)