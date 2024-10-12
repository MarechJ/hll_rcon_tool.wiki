# Table of Contents

- [Table of Contents](#table-of-contents)
- [Kill/TK webhooks](#kill/tk-webhooks)
- [Examples](#examples)

# Kill/TK webhooks
A list of Discord webhook URLs to send kill/team kill messages to.

See [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Discord-Integration#create-a-webhook) to learn how to create a webhook.

You can set as many URLs as you want, but these are updated sequentially, not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

# Examples
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/..."
    }
  ],
  "send_kills": false,
  "send_team_kills": true
}
```