🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Webhooks / [Kill/TK](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Kill-TK)
***

![image](https://github.com/user-attachments/assets/b4925b5e-916b-4fa1-b5d4-a61c97de1154)

A list of Discord webhook URLs to send kill/team kill messages to.

⚠️ This webhook sends a *lot* of messages and may trigger [Discord's webhook rate limitation](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#rate-limits) if used with others spammy webhooks like chat or automods.

> [!NOTE]
> If you dont know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#create-a-webhook).

You can set as many URLs as you want, but these are updated sequentially, not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

The syntax to enter users/roles IDs is a bit tricky.  
Have a look at [this](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#how-to-enter-userrole-ids-in-the-code-settings) to get an example.

### Example (CODE view)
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