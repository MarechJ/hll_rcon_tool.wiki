🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Settings / [Welcome message](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Settings-%E2%80%90-Welcome-message)
***

![image](https://github.com/user-attachments/assets/b4d089d5-11e0-41fd-8979-2ce8409e79bb)

| Lobby | Ingame |
| --- | --- |
| ![image](https://github.com/user-attachments/assets/f6f29d13-6139-41ba-b746-cf98b9ff7b02) | ![image](https://github.com/user-attachments/assets/9b5ac69f-bc83-40a8-98ae-11a96c45a4a6) |
| On PC, you'll also see it in a beige panel, on the bottom-right corner of the deployment screen. | This is the text that is displayed in transparency on the left side of the screen when a player enters the map, right after he has connected to the server. |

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
```
{servername}
{nextmap}
{maprotation}
{vips}
{randomvip}
{votenextmap_line}
{votenextmap_noscroll}
{votenextmap_vertical}
{votenextmap_by_mod_line}
{votenextmap_by_mod_vertical}
{votenextmap_by_mod_vertical_all}
{votenextmap_by_mod_split}
{total_votes}
{winning_maps_short}
{winning_maps_all}
{scrolling_votemap}
{online_mods} (names of the moderators that are logged in CRCON)
{ingame_mods} (names of the moderators that are playing)
```
Please keep in mind every change made in this text will trigger another display of it ingame.
That includes the changes triggered when using {variables}. This IS quite annoying for the players, as the displayed text hides the left side of their screen.

So : prefer a static message, without any {variable} text.

If you want to say something fast to all the players, prefer using a [broadcast message](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Settings-%E2%80%90-Broadcast-message).