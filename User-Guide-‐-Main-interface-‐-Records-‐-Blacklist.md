🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Records / [Blacklist](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Records-%E2%80%90-Blacklist)
***

![image](https://github.com/user-attachments/assets/e10a7c7a-fe98-4086-bf8d-8212d47573c2)

Here you can create and manage your different blacklists and the plyers that have been sent into them.

## Managing blacklists

By default, CRCON comes with a unique `Default` blacklist.  

![image](https://github.com/user-attachments/assets/9e206e5b-c983-4ac3-aee9-9b8dfbf4b316)

You can use it as your unique one, throwing all the bad guys in there, whatever the reason they deserve to be in.

This has drawback, though :  
As each blacklist can only have one action (`Kick Only`, `Ban On Connect`, `Ban Immediatly`), and only one broadcast option (`enable on all servers` activated or not), all the players will be threated the same, whatever they did.

So if you want some of the blacklisted guys to be `Kick Only` and others to be `Ban Immediatly`, or if you don't want to apply your #server1 blacklist to your #server2, you'll have to create different blacklists.

## Name

You can choose any blacklist name. Even the `Default` one can be renamed.

## Action

Available : `Kick Only`, `Ban On Connect`, `Ban Immediatly`

### Kick Only
| | Instant kick | Enter the queue next time | See reason message |
| --- | --- | --- | --- |
| Player on server | Yes | Yes | On each try |
| Player offline | | Yes | On each try |

- If the player is on the server at the moment he enters the blacklist, he will be kicked at once. The reason message will be displayed on kick screen.

#### Kick Only

- If the player isn't on the server at the moment he enters the blacklist, he will be allowed to enter the queue, but will be kicked when entering the server. The reason message will be displayed each time.

#### Ban On Connect

- If the player isn't on the server at the moment he enters the blacklist, he won't be allowed to enter the queue. He will be banned at once. The reason message will be displayed only one time.

#### Ban Immediatly

- If the player isn't on the server at the moment he enters the blacklist, he won't be allowed to enter the queue. He won't see the reason message.

## Servers

If you manage more than one game server in your CRCON, you can choose to share the blacklists between them, either choosing the ones you want to share the blacklit with, either enablig the `Enable on all servers` switch.