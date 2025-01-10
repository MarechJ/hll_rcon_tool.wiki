🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Additional Setup / [Discord Integration]()
***

## Menu

- [General useguides for webhooks](#general-useguides-for-webhooks)
  - [Security and privacy](#security-and-privacy)
  - [Rate limits](#rate-limits)
- [Create a webhook](#create-a-webhook)
- [Find user/role IDs](#find-userrole-ids)
- [How to enter user/role IDs in the CODE settings](#how-to-enter-userrole-ids-in-the-code-settings)

## General useguides for Discord webhooks

### Security and privacy

Webhooks are unique links having all permissions on a Discord channel.

> [!CAUTION]
> Never share a complete webhook on a public forum or with a person you do not fully trust,  
> as, having it, anybody can post anything in your Discord channel.  
> If you want to transmit settings containing a webhook, you should redact it before doing so.

### Rate limits

> [!WARNING]
> Discord enforces some rules about the number or data volume the webhooks can use.  

We don't know the numbers for sure, but having all the CRCON webhook features enabled on a crowded server can trigger Discord's rate limiting process.  
Your webhooks will stop functioning without any prior alert or notification.  
The only way to confirm you're actually limited by Discord is to look into `log_even_loop_1.log`,  
where you'll see this error message repeated for each webhook sending command :
```
429 Too Many Requests (error code: 0): You are being blocked from accessing our API temporarily
due to exceeding our rate limits frequently.
Please read our docs at https://discord.com/developers/docs/topics/rate-limits
to prevent this moving forward.
```

If you've been rate limited (or if you do not want to be), you have to disable some webhooks.  
Keep in mind some are more useful than others, and some are way more spammy than others, too.

<table>
  <tbody>
    <tr>
      <th>Here are the ones you want to keep</th>
      <th>These ones are secondary</th>
      <th>These are only useful for debugging purposes</th>
    </tr>
      <td valign="top" nowrap>
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Audit">Audit</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Admin-Ping">Admin ping</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Watchlist">Watchlist</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Seeder-VIP-Reward">Seeder VIP Reward</a>
      </td>
      <td valign="top" nowrap>
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Camera">Camera</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Chat">Chat</a> (super spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Kill-TK">Kill/TK</a> (super spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Log-Line">Log Line</a> (can be spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Scorebot">Scorebot</a> (read <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Scorebot#increase-refresh-delay-optional">this</a>)
      </td>
      <td valign="top" nowrap>
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Level">Level</a> (super spammy)<br />
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-No-Leader">No Leader</a> (super spammy)<br />
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Seeding">Seeding</a> (super spammy)<br />
● (automod) <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-No-Solo-Tank">No Solo Tank</a> (super spammy)<br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-TK-Ban-On-Connect">TK Ban On Connect</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Name-kicks">Name Kicks</a><br />
● <a href="https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Expired-VIP">Expired VIP</a>
      </td>
    </tr>
  </tbody>
</table>

## Create a webhook

https://github.com/user-attachments/assets/99aec62f-48e7-48fb-b85a-695ffdc17c33

## Find user/role IDs

1. Enable Developer Mode in Discord User Settings.
2. Right-click on username and copy the ID.
3. Click on username, then right-click on any role and copy the ID.

https://github.com/user-attachments/assets/bb285bb0-2780-4177-bc7e-0c217d058c39

## How to enter user/role IDs in the CODE settings

Some CRCON webhook features allow to ping Discord users and/or roles while sending the message.  
This is really useful if, for example, you want your admins to get a Discord notification when a player enters a trigger word (ie "@admin") in games's chat.

The syntax to enter them in CRCON's settings pages is a bit tricky.

Here's an example for the [Admin Ping Webhook](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Admin-Ping) that could apply elsewhere.

Have a close look at the characters around the IDs :
- the users IDs are embraced by these `<@ ... >`  
- the roles IDs are embraced by these `<@& ... >`  
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/1115332123456354152/g-AS123456XLpy8Yr22HdkEMLwwwgip6A0GnbudDmPuXq2gdJHYgiwX1qATOxO9c37QW",
      "user_mentions": [
        "<@178752621234569456>",
        "<@178712345690123456>"
      ],
      "role_mentions": [
        "<@&1115312345699013918>",
        "<@&1115312345612345618>"
      ]
    }
  ],
  "trigger_words": [
    "@admin",
    "!admin"
  ]
}
```