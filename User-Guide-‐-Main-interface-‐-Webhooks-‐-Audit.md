🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Webhooks / [Audit](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Audit)
***

![image](https://github.com/user-attachments/assets/13a68a3a-a8a4-45fb-8a78-cc6be6c2ff6d)

A list of Discord webhooks URLs to send audit messages to.

> [!NOTE]
> If you don't know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#create-a-webhook).

It's recommended to set this, so that kicks, bans, map changes, etc. will be shown in Discord.

You can set as many URLs as you want, but these are updated sequentially, not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

### Example (CODE view)
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/..."
    }
  ]
}
```