🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Automods / [No Leader](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-No-Leader)
***

This automod has 4 steps :
  1. internal notice (no message/action) (X times) ;
  2. warning via direct message (Y times) ;
  3. punish (Z times) ;
  4. kick

> Note  
The state cycle for a given squad only resets once it finally has an officer.
So, for example, if you disabled the kick and have 3 punishes configured, once the 3 punishes are through, that's it : nothing will happen anymore for that squad, even if they still don't have an officer.

>Note 2  
notes, warnings, punishes and kicks are tracked per player, not at the squad level.
So if a player joins a squad that already received 3 punishes and will be kicked next, the new player will start at the first punish (so he won't be kicked).

# Table of Contents

- [Table of Contents](#table-of-contents)
- [Parameters](https://github.com/MarechJ/hll_rcon_tool/wiki/Level-auto-mod#parameters)
  - ["enabled"](https://github.com/MarechJ/hll_rcon_tool/wiki/Level-auto-mod#enabled)
  - ["dry_run"](https://github.com/MarechJ/hll_rcon_tool/wiki/Level-auto-mod#dry_run)
  - ["discord_webhook_url"](https://github.com/MarechJ/hll_rcon_tool/wiki/Level-auto-mod#discord_webhook_url)
  - ["whitelist_flags"](https://github.com/MarechJ/hll_rcon_tool/wiki/Level-auto-mod#whitelist_flags)
  - ["dont_do_anything_below_this_number_of_players"](https://github.com/MarechJ/hll_rcon_tool/wiki/Level-auto-mod#dont_do_anything_below_this_number_of_players)

(TODO)

Use https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Level as an example