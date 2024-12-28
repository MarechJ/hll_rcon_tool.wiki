🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Automods / [Seeding](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Seeding)
***

This automod enforces different seeding rules :
- forbids defined roles
- forbids defined weapons usage
- forbids the capture of the 4th point, forcing the fight to stay on middle point

This automod has 3 steps:
  1. warning via direct message (Y times) ;
  2. punish (Z times) ;
  3. kick

> [!Note]  
> The state cycle for a given player only resets once the rule-violation is fixed.  
> So, for example, if you disable the kick and have 3 punishes configured, once the 3 punishes are through, that's it : nothing will happen anymore to the players, even if they still break seeding rules.

(TODO)

Use https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Level as an example