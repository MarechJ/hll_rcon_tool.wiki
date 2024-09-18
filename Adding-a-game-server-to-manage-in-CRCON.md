## Adding a game server to manage in CRCON

You have to edit two files to add a second server part in them :  
(Note : obviously, if you want to add a *third*, *fourth*, etc server, adapt this guide to your needs)

First : add this at the end of your `.env` file ([see README #2 for notes](https://github.com/MarechJ/hll_rcon_tool/#2-edit-the-environment-config-file)) :
```
#########################################################################################
###                                     SERVER 2                                      ###
#########################################################################################

# -----------------------------
# Server Details
# -----------------------------
HLL_HOST_2=
HLL_PORT_2=
HLL_PASSWORD_2=

# -----------------------------
# RCON Web Settings
# -----------------------------
RCONWEB_PORT_2=8011
RCONWEB_PORT_HTTPS_2=9011
PUBLIC_STATS_PORT_2=7012
PUBLIC_STATS_PORT_HTTPS_2=7013

GTX_SERVER_NAME_CHANGE_USERNAME_2=
GTX_SERVER_NAME_CHANGE_PASSWORD_2=

SENTRY_DSN_2=

SERVER_NUMBER_2=2
HLL_REDIS_DB_2=2
```
Then edit `compose.yaml` :
-  add a `server2` network on top :
```
networks:
  common:
  server1:
  server2:
```
- add the whole part you'll find in `docker-templates/ten-servers.yaml` at the end (do not fill any info, just copy-paste it as it is at the end of your `compose.yaml`).
```
########### SERVER 2  #############
```
Then restart CRCON and follow the [README steps #6 and #7](https://github.com/MarechJ/hll_rcon_tool/#6-prepare-to-configure-users) to configure the `server_url` parameter for the second server.

You don't have to configure users again (README step #8) : the existing ones will have access to the second server.