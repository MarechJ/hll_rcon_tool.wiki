🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Others / [Steam API](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Steam-API)
***

![image](https://github.com/user-attachments/assets/4626d0d6-e490-4c9a-bdb8-1bd7b17c7ee4)

The steam API is used to retrieve Steam players profile infos : 
- country flags that will be displayed on [Live view](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-main-interface-%E2%80%90-Views-%E2%80%90-Live) and [player's datasheets](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Records-%E2%80%90-Players).  
- VAC and game bans that will be used by [a feature that kicks or bans players](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-VAC-Game-bans).

> [!TIP]
> You can get your own key from: <https://steamcommunity.com/dev/apikey>

### It should look like this :

(in VISUAL view)
```
8E5DD6D5B65A123456799EE7A8EDBEDC
```
(in CODE view)
```json
{
  "api_key": "8E5DD6D5B65A123456799EE7A8EDBEDC"
}
```