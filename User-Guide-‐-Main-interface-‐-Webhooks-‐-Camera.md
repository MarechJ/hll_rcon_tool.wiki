🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Webhooks / [Camera](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Camera)
***

![image](https://github.com/user-attachments/assets/9332cb8f-dafa-4c67-b85e-c0d99a4aab6f)

A list of Discord webhooks URLs and user/role IDs to mention when a player enters admin camera.

> [!NOTE]
> If you don't know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#create-a-webhook).

You can set as many URLs as you want, but these are updated sequentially not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

The syntax to enter users/roles IDs is a bit tricky.  
Have a look at [this](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#how-to-enter-userrole-ids-in-the-code-settings) to get an example.

### Example (CODE view)
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/...",
      "user_mentions": [
        "<@1234...>"
      ],
      "role_mentions": [
        "<@&1234...>"
      ]
    }
  ]
}
```