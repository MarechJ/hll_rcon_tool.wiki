# Table of Contents

- [Table of Contents](#table-of-contents)
- [Chat webhooks](#chat-webhooks)
- [Examples](#examples)

# Chat webhooks
A list of Discord webhook URLs and user/role IDs to send in game chat to.

See [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Discord-Integration#create-a-webhook) to learn how to create a webhook.

Unfortunately, as of v15.2 of the game, this feature is only available to PC (Steam / GamePass) users, as it requires keyboard inputs.

You can set as many URLs as you want, but these are updated sequentially not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

# Examples
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/..."
    }
  ],
  "allow_mentions": false
}
```