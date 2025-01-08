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

Webhooks are unique links having all permissions on a Discod channel.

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
      <td valign="top" nowrap>● [Audit](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Audit)<br />
● [Admin ping](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Admin-Ping)<br />
● [Watchlist](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Watchlist)<br />
● [Seeder VIP Reward](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Seeder-VIP-Reward)</td>
      <td valign="top" nowrap>● [Camera](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Camera)<br />
● (super spammy) [Chat](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Chat)<br />
● (super spammy) [Kill/TK](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Kill-TK)<br />
● [Log Line](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Log-Line)<br />
● [Scorebot](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Scorebot)</td>
      <td valign="top" nowrap>● (super spammy) (automod) [Level](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Level)<br />
● (super spammy) (automod) [No Leader](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-No-Leader)<br />
● (super spammy) (automod) [Seeding](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Seeding)<br />
● (super spammy) (automod) [No Solo Tank](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-No-Solo-Tank)<br />
● [TK Ban On Connect](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-TK-Ban-On-Connect)<br />
● [Name Kicks](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Name-kicks)<br />
● [Expired VIP](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Expired-VIP)</td>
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
