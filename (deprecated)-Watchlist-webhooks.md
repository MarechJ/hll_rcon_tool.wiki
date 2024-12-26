# Table of Contents

- [Table of Contents](#table-of-contents)
- [Watchlist webhooks](#watchlist-webhooks)
- [Examples](#examples)

# Watchlist webhooks
A list of Discord webhook URLs and user/role IDs to mention when a watched player connects to the server.

See [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Discord-Integration#create-a-webhook) to learn how to create a webhook.

You can set as many URLs as you want, but these are updated sequentially not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

# Examples
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/...",
      "user_mentions": [
        "<@1234>"
      ],
      "role_mentions": [
        "<@&1234>"
      ]
    }
  ]
}
```