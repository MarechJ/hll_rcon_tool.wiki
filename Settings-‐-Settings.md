# Table of Contents

- [Table of Contents](#table-of-contents)
* [HLL Game Server Settings](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#hll-game-server-settings)
    - [Welcome Message](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#welcome-message)
    - [Broadcast Message](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#broadcast-message)
    - [Manage VIPs](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-vips)
    - [Manage Console Admins](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-console-admins)
    - [Server Parameters](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#server-parameters)
        - [Teamswitch cooldown (minutes)](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#teamswitch-cooldown-minutes)
        - [Idle autokick (minutes)](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#idle-autokick-minutes)
        - [Max queue length](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#max-queue-length)
        - [Autobalance threshold](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#autobalance-threshold)
        - [Maximum ping (ms)](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#maximum-ping-ms)
        - [Vip slots](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#vip-slots)
        - [Auto balance enabled](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#auto-balance-enabled)
        - [Vote kicks allowed](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#vote-kicks-allowed)
        - [Vote kick threshold](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#vote-kick-threshold)
        - [Profanities](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#profanities)
* [Advanced RCON Settings](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#advanced-rcon-settings)
    - [Automated broadcast cycle](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#automated-broadcast-cycle)
    - [Manage your personal text history](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-your-personal-text-history)
        - [punishments](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#punishments)
        - [welcome](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#welcome)
    - [Manage shared standard messages](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-shared-standard-messages)
        - [punishments](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#punishments-1)
        - [welcome](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#welcome-1)
        - [broadcast](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#broadcast)
    - [Add player to watchlist](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#add-player-to-watchlist)
    - [Manage services](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-services)
    - [Auto votekick](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#auto-votekick)
    - [Camera notification](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#camera-notification)
    - [Real VIP](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#real-vip)
    - [Server name](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#server-name)
    - [Autosettings](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#autosettings)
* [More Options](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#more-options)
    - [Clear Application Cache](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#clear-application-cache)
    - [Reconnect to gameserver](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#reconnect-to-gameserver)

# HLL Game Server Settings

## Welcome Message

This is the text that is displayed in transparency on the left side of the screen when a players enters the map, right after he has connected to the server.  
On PC, you'll also see it in a beige panel, on the bottom-right corner of the deployment screen.

You can enter any text you want in there.  
ie :  
```
Welcome to the XYZ server !
Join us on discord.gg/myclan

Rules:
No teamkilling, No insults, ...
```

Be advised you can't choose the text formatting.  
It will be displayed left-aligned in game, and centered in the deployment screen.

You can use variables to retrieve infos from the server :
- `{servername}`
- `{nextmap}`
- `{maprotation}`
- `{vips}`
- `{randomvip}`
- `{votenextmap_line}`
- `{votenextmap_noscroll}`
- `{votenextmap_vertical}`
- `{votenextmap_by_mod_line}`
- `{votenextmap_by_mod_vertical}`
- `{votenextmap_by_mod_vertical_all}`
- `{votenextmap_by_mod_split}`
- `{total_votes}`
- `{winning_maps_short}`
- `{winning_maps_all}`
- `{scrolling_votemap}`
- `{online_mods}` (names of the moderators that are logged in CRCON)
- `{ingame_mods}` (names of the moderators that are playing)

Please keep in mind every change made in this text will trigger another display of it ingame.  
That includes the changes triggered when using {variables}.
This IS quite annoying for the players, as the displayed text hides the left side of their screen.

So : prefer a static, without any {variable} text.

If you want to say something fast to all the players, prefer using a [broadcast message](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#broadcast-message) (see below).

## Broadcast Message

These are the scrolling texts that are displayed in the top-left corner of the screen.  
You can set one using the "Broadcast message" text entry,  
or as many as you want using the [Automated broadcast cycle](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#automated-broadcast-cycle).

You can use the same {variables} as in the [Welcome Message](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#welcome-message).

## Manage VIPs

The VIPs are stored in a file, on your game server itself.  
Here you can download or upload a backup of this file.

You can also add a VIP to any player, as long as you know its unique ID.  
You may prefer using the dedicated VIP ("star") icon on Live or Game views, or even the player's profile to do so, as it won't need you to know/enter the ID.

## Manage Console Admins

Here you can define the players that will be allowed to use CRCON and the ingame moderation tools (mainly, the admin cam).

You may prefer to do it in the CRCON's [admin interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Admin-Interface).

## Server Parameters

### Teamswitch cooldown (minutes)

The time, in minutes, the player has to wait before being able to change team.  
Min : 0 (never)  
Max : 30  
Recommended : 5-10

### Idle autokick (minutes)

The time, in minutes, the server will wait to kick an idling player.  
Min : 0 (never)  
Max : 200  
Recommended : 5-10

### Max queue length

The number of queue slots.  
Min : 1  
Max : 6  
Recommended : 6

### Auto balance enabled

Enable/disable the [Autobalance threshold](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#auto-balance-enabled) (see below).

### Autobalance threshold

The maximum difference in the number of players in the two teams.  
Min : 0 (the numbers must match, so if there is 40 in Axis and 39 in Allies, any incoming player must enter Allies)  
Max : 50 (so you could have 99 players in Axis and 1 in Allies)  
Recommended : 2-5

### Maximum ping (ms)

The maximum latency ("ping") the player can reach to enter/stay connected to the game server.  
This will be observed during the whole time the players is connected.  
So beware of instable connections, where a player may reach a sudden higher ping peak during some seconds : he will be instant kicked.  
Min : 0 (disable)  
Max : 2000  
Recommended : whatever fits your playerbase higher latency value + 100 ms to avoid kicking them during peaks.

### Vip slots

The number of slots that will remain free to permit your VIP players to enter without being queued.

This one is a bit tricky, as CRCON uses a clever way to manage the free VIP slots :  
Any VIP player will be allowed to enter at once as long as there is a free VIP slot.  
When entered, he will get a "non VIP" slot as soon as a player will leave the server, thus freeing the VIP slot for the next VIP player to enter.

So, you can set only ONE VIP slot and still be able to satisfy all your VIP players : as long as there's non VIP players on the server, the VIP slot will always be free.  
This behavior has been verified on a game server with >40 VIPs that is 99% full during 10 hours a day.

Note there's nothing you can do to force the entrance of a VIP player on a 100% full server (well... You can kick someone to free a slot...).

Min : 0 (disabled)  
Max : 100 (only VIP players can enter)  
Recommended : 1

### Vote kicks allowed

Enable/disable the ingame votekick feature.

When enabled, any player can call for an ingame vote to kick another one out.

This settings can be automatically enabled/disabled using the [Auto votekick](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#auto-votekick) feature.

### Vote kick threshold

Sets the number of votes needed to validate the kick, based on the number of players in the team.

This has to be formatted as pairs (number of players + votes), separated by commas.  
The first pair must start at 0 :  
ie :  
`0,3,10,6,20,11,30,16,40,21` means :  
- you have to obtain 3 votes to kick a player if there's 0-10 players ingame ;
- 6 votes (10-20 players ingame) ;
- 11 (20-30) ;
- 16 (30-40) ;
- 21 (>40).

### Profanities

These are the words that will be redacted in game's chat (ie : `badword` will be displayed as `*******`).

Beware : there is a bug in game server's code :  
do NOT use any word that is in your game server's title, as it will be redacted too !

# Advanced RCON Settings
## Automated broadcast cycle

Auto broadcasts are defined as is :  
- each line is a different broadcast ;
- at the beginning of the line, you'll set the time (in seconds) the script will wait before displaying the next line.

ie : 
```
60 This is a first thing to broadcast
30 This is a second thing to broadcast
50 This is a third thing to braodcast
```  
Here, the first broadcast will be displayed ONCE, then disappear.  
The second line will appear 60 seconds later.  
The third line will appear 30 seconds later.
The first line will appear again 50 seconds later.

As the text disappears after being displayed only ONE time, you'll want to repeat it on the same line to obtain a scroll effect :  
ie : 
```
60 This is a first thing to broadcast --- This is a first thing to broadcast --- This is a first thing to broadcast
30 This is a second thing to broadcast --- This is a second thing to broadcast --- This is a second thing to broadcast
50 This is a third thing to braodcast --- This is a third thing to braodcast --- This is a third thing to braodcast
```
You can use the same {variables} as in the [Welcome Message](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#welcome-message).

## Manage your personal text history

### punishments
When you enter a reason in the message/punish/kick form, you can choose to "save it as a template", thus being able to reuse it later.

That's the place you can see (and delete) the texts you saved.

Note these are only stored for your personal usage :  
this not the same as those in [shared standard messages](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-shared-standard-messages), that can be used by all the CRCON users.

### welcome

When you enter text in the [Welcome](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#welcome-message) form, you can choose to "save it as a template", thus being able to reuse it later.

That's the place you can see (and delete) the texts you saved.

Note these are only stored for your personal usage :  
this not the same as those in [shared standard messages](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-shared-standard-messages), that can be used by all the CRCON users.

## Manage shared standard messages
### punishments
### welcome
### broadcast

Here you can enter any text that will be used in the shared presets, available to all CRCON users.

Note :  
You can enter different texts,  
each individual one must be written on a SINGLE line.  
If you want the text to be displayed on multiple lines, you'll have to use the `\n` escape sequence to indicate a new line.

ie :  
```
This is a single line text.

This is a text that displays this first line\nAnd this second line.
```

## Add player to watchlist

If you have set [Watchlist webhooks](https://github.com/MarechJ/hll_rcon_tool/wiki/Watchlist-webhooks), you'll get a new Discord post (and ping if configured) for any watchlisted player that enters the server.

Hint : You may prefer using the dedicated watchlist ("eye") icon on either Live or Game views, or even the player's profile, as it won't need you to know/enter the player's ID. 

## Manage services
CRCON relies on differents services to run.  
These switches enable/disable them on the fly, so you don't have to reload/restart the whole CRCON on your VPS.

### Autosettings
Autosettings is a set of different commands that are being applied when conditions are met.  
They have the ability to control almost all the CRCON's features in one place.  
ie :  
You can have different parameters (Idle autokick, Autobalance threshold, etc) according to different hours of the day and/or the number of players on the server.

Full description of the service's features can be found in the [Autosettings](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#autosettings) chapter.

## Auto votekick

Here you'll set the conditions to enable/disable the [votekick](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#vote-kicks-allowed) feature.

That will observe the number of ingame OR online moderators and enable/disable the votekick accordingly.

Ingame moderators are those who are actually playing the game on the server.  
Online moderators are those who are logged in CRCON's interface.

## Camera notification

That will inform the players whenever an admin enters the Admin Camera mode (only available on PC-servers as of v15.2 of the game).

You can choose to send a broadcast message or change the Welcome message.

Be advised changing the Welcome message is NOT recommended,  
as it will display the cam message, then the default text some seconds after,  
hiding the left-part of all the players screen two times on each camera entrance.

## Real VIP

This is a legacy option that shouldn't be used.  
You can set a "min" and "max" VIP slots that will allow VIP players to enter.

Note that [VIP slots](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#vip-slots) are more efficient.

## Server name

If your game server is hosted on GTX (maybe on others [to be confirmed], as long as they allow SFTP access to your files), you can change the server's name without restarting it.

You'll first have to set :  
- the SFTP credentials in your `.env` file (refer to the [installation ](https://github.com/MarechJ/hll_rcon_tool/wiki/Installation#3-create-configuration-file-env)procedure) ;
- the game server IP and SFTP port in the [GTX Server Name Change](https://github.com/MarechJ/hll_rcon_tool/wiki/GTX-server-name-change) settings.

Note the new name will only be visible after a map change.

## Autosettings

Please refer to the dedicated [User Guide : Autosettings](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings) page.

# More Options

## Clear Application Cache

Clicking on this will flush the internal cache used by different CRCON parts.  
That could be used for debugging purposes.  
Don't use it for no reason, as it forces a lot of data to be recalculated/reloaded.

## Reconnect to gameserver

Same as above : don't use this until being instructed to do so by the CRCON techies :)