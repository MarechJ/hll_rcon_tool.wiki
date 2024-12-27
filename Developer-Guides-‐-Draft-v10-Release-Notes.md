🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Developer Guides / [Draft v10 Release Notes](https://github.com/MarechJ/hll_rcon_tool/wiki/Developer-Guides-%E2%80%90-Draft-v10-Release-Notes)
***

# v10.0.0

# What's Changed?

I know this is long but **please** read the release notes entirely before upgrading.

We made a big refactor so that almost every feature can be controlled through Auto Settings.

Abu was kind enough to change how the `blacklist` feature works to better support multiple servers, see `Blacklist Changes` below for details

ElGuillermo was kind enough to spend the time and effort to standardize parameters between all of the different automods and test it on his server. See `Automod Changes` below for details.

We also renamed a lot of endpoints and parameter names for internal consistency since we were making breaking changes anyway, thanks to Dorf for suggesting it and providing some specific examples of what could be improved.

I failed to take good notes while working on this and the number of changes started to spiral, so my apologies but the change list and bug fixes are likely incomplete.

**If you write tools that use the API** please review the wiki (https://github.com/MarechJ/hll_rcon_tool/wiki/v9.x-to-v10.0.0-API-Changes) for notes on what has changed and if you find missing or incomplete info please let us know or correct it yourself since it's on the wiki

I know this is not an easy upgrade but I hope you understand this helps us put out a better and more maintainable project.

# 🚀 Features
* The auto generated API documentation (`/api/get_api_documentation`) provides better and more detailed information on parameter types, return types, if the endpoint works with Auto Settings and what HTTP methods it accepts
* Auto Settings is now enabled by default but with an empty ruleset
* The `blacklist` feature is now much more flexible (see the section for details)!
* There is a new websocket endpoint `ws/barricade` for integration with an upcoming project from Abu
* You can now manage blacklists/VIP status on the live view (Dorf)
  * The temp/perma ban buttons have been removed from the live view (you should use the blacklist button instead)
  * If you still want to perform a game server temp or perma ban the buttons are available in the `History > Players` area
* Auto mod parameters have been standardized (see `Automod Changes` below)

# 🐛 Bug Fixes
* Scorebot will show the elapsed match time as 0 seconds if the match start time is unavailable
* The compose templates did not specify build instructions for the frontend image
 **If you ever build your own images you should fix your compose files:**

   * Compare your `compose.yaml` file to `docker-templates/one-server.yaml` and copy the definitions at the top (between `networks` and `services`) and replace yours. Each definition will start with an `x-` (for instance `x-backend`)
   * This will ensure that any images you build yourself will be tagged/built correctly
* The `get_own_user_permissions` endpoint would not show permissions that were parts of groups
   * This endpoint will now also show the groups a user is a member of
* Temp/perma bans done through the UI will not forward automatically to other connected game servers, you should do this with the **blacklist** feature!

# Auto Settings Changes

You can now control almost every feature of CRCON through auto settings! If you use the `api/get_api_documentation` endpoint the `auto_settings_capable` field will show you if you can use it or not.

This lets you do awesome things like enabling or disabling something such as the seeding auto mod based off of time of day.

**For the `user_config`** endpoints and **only** those settings (for example `set_auto_mod_seeding_config`) you can provide **partial** values and only the provided values will change. All other commands require you to pass every required parameter.

For example you can pass just the `enabled` parameter so you don't have to duplicate all of your other settings:

```json
"rules": [
    {
      "commands": {
        "set_auto_mod_seeding_config": {
          "enabled": true
        }
      },
      "conditions": {
        "player_count": {
          "max": 30,
          "min": 0
        }
      }
    }
]
```

# Blacklist Changes

The old style (CRCON `v9` and before) blacklist was an all or nothing way of storing `permanent` bans in CRCON because `permanent` and `temporary` bans are stored on the game server and aren't retained if your game server is deleted, you move providers, etc.

The blacklist also applied across CRCON as a whole, it was not possible to blacklist a player from only a single or multiple servers if you manage more than 1 server without it applying to **every** server.

The new style blacklist allows you a lot more freedom.

Blacklist management is done in the UI under `History > Blacklists`

**You should utilize the blacklist feature instead of the old style temp/perma ban commands.**

**By using the blacklist your bans are stored in your CRCON database, native game server perma/temp bans are stored on the game server and will be lost if you move game servers, reinstall your game server, your GSP loses the file, etc.**

## What is a blacklist?

A blacklist is now a collection of bans (`temporary` and/or `permanent`), a list of servers to which they apply and a `Sync Method`.

To create a `permanent` ban, simply leave the expiration date blank when you create a `blacklist` record.

`temporary` bans are any ban that is created with an expiration date and will be automatically expired once the time limit is up.

Access your blacklists under `History > Blacklists` and then click the `MANAGE LISTS` button.

## What is a sync method?

A `sync method` is the action CRCON will take when a player on a blacklist connects to the game server.

When choosing a `sync method` you should consider whether you want a banned player to be able to queue (takes a place from an unbanned player) or not.

A player will also only see the reason they are banned if they are on the server at the time they are banned or on their first connection.

Any method besides `ban immediately` will **allow a player to connect and play if your CRCON is not running** so if this is a concern to you, you should choose `ban immediately`. The old style blacklist would only ban a player once they connected, so this shouldn't be a significant concern.

### Kick

A player can join the queue and then will be kicked when they connect to the game server. This provides full flexibility with ban reason formatting and is highly recommended if you commonly enable or disable the blacklist from specific servers.
 

### Ban on Connect

A player can join the queue and will then be banned (either `temporary` or `permanent` based on the type of ban you applied when you created it) when they connect to the game server.

### Ban Immediately

The ban will immediately be propagated to the game server. This makes it significantly less likely for players to slip through due to temporary connection hiccups, and they will not be able to queue. However, they won't ever be able to see the ban reason unless they were online at the time of being blacklisted. This method is not recommended if you intend to commonly edit the blacklist or any of its bans.

# Automod Changes

The various auto mods were written at different times by different people and thus were inconsistent.

ElGuillermo spent the time to standardize parameters between them to make their behavior consistent.

The following parameters were added:

- `dry_run` in `Level` and `Seeding` ;
- `whitelist_flags` in `Level`, `NoLeader` and `Seeding` ;
- `immune_roles` in `Seeding` ;
- `immune_player_level` in `Seeding` and `NoSoloTank` ;
- `min_squad_players_for_punish` in `Level` and `Seeding` ;
- `min_server_players_for_punish` in `Level`, `Seeding` and `NoSoloTank` ;
- `min_squad_players_for_kick` in `Level` and `Seeding` ;
- `min_server_players_for_kick` in `Level`, `Seeding` and `NoSoloTank`.

The new fields should take on their default values when upgrading without you needing to do anything, but you should **back up your automod configs before upgrading** just to be safe.

# Upgrade Instructions

## Blacklists

No action is required unless you want to change from the default settings. **All of your old blacklist bans have been automatically migrated to the new method.**

As part of the upgrade CRCON has migrated these bans to the `Default` blacklist.

**Please note that any bans you create AFTER upgrading will not apply if you downgrade and you would need to manually blacklist them IF you were to downgrade to a previous version (any version before v10)**

**The old style blacklist bans have been preserved in your database in the event you downgrade**

## Auto Settings

Your auto settings are just a blob of JSON that CRCON parses and uses to control features. Because we renamed stuff internally **you must update your auto settings or they won't work**.

Luckily I made you a website that will do it for you! https://as.squidds.tv/ All you have to do is pick versions from the drop down, paste in your auto settings and click `Convert your Auto Settings` (which you will then put into CRCON after you upgrade).

It is **your responsibility to save a backup** of your auto settings before you upgrade, I didn't spend a lot of time on this site. It might not work correctly, or it might have bugs in it, who knows!

If you don't want to use it, you will have to manually update each command name/parameter name that was changed.

**If you don't do this your auto settings aren't going to work properly.**

## Chat Commands

Any chat command variable that referenced a `steam_id_64` now uses `player_id`

For example, `last_victim_steam_id_64` is now `last_victim_player_id`

**You must manually change these after you upgrade** it is not automatic.

## Upgrade Steps:

1. Backup your auto settings for each server (just save the raw text somewhere)
1. Backup each of your auto mod configs for each server (just save the raw text somewhere)
  1. These should upgrade automatically, the backup is just for your reference if there are issues
2. Follow the steps below to fetch the new images and start up CRCON again
3. Update your auto settings for each server (you need to paste the updated version into the box on the settings page and save it)
4. Update your chat commands if you used any of the `_steam_id_64` variables 

```
docker compose down
git fetch --tags
git checkout feat/banlists
docker compose pull
docker compose up -d redis
docker compose exec redis redis-cli flushall
docker compose up -d
```

## Downgrade Steps:

You should try to avoid downgrading from a `v10.x` install to a `v9.x` unless you have a good reason, you have to take manual steps to keep your bans up to date.

**Before shutting down your containers and pulling older images, you must manually reverse the database migration that was applied**

1. **Prior to shutting down your containers and pulling a `v9.x` release**
1. Reverse the database migration: `docker compose exec maintenance alembic downgrade -1`
2. Shutdown the containers: `docker compose down`
3. Update `TAGGED_VERSION` in your `.env` to the specific version you want
4. Pull new images `docker compose pull`
5. `docker compose up -d redis`
6. Clear the redis cache: `docker compose exec redis redis-cli flushall`
7. Start your containers again `docker compose up -d`
8. Revert your auto settings to the old style (you did back them up before upgrading correct?)
9. Revert any chat commands that use `_player_id` to `_steam_id_64` 

**Any `blacklist` bans you added don't exist as old style bans!** You would have to manually reban them once you downgrade. The database upgrade will also only run the first time you were to upgrade to `v10`, meaning if you downgrade and then upgrade again, those bans you added between would not be preserved.