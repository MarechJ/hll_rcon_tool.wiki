🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Settings / [Broadcast message](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Settings-%E2%80%90-Broadcast-message)
***

These are the scrolling texts that are displayed in the top-left corner of the screen.

You can set as many you want.

The leading number is the delay (in seconds) that will be observed before displaying the next message.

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