🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Developer Guides / [CRCON API](https://github.com/MarechJ/hll_rcon_tool/wiki/Developer-Guides-%E2%80%90-CRCON-API)
***

## Menu

- [CRCON API](#crcon-api)
  * [CRCON API Endpoint Documentation](#crcon-api-endpoint-documentation)
- [Generate an API token](#generate-an-api-token)
- [Accessing CRCON API](#accessing-crcon-api)
  * [Curl Example](#curl-example)
  * [Python Example](#python-example)
- [API Browser Tools](#api-browser-tools)

***

## CRCON API
There is an API for CRCON available at ```http://(your VPS IP):8010/api/```

### CRCON API Endpoint Documentation
You'll find a list of endpoints and related documentation at ```http://(your VPS IP):8010/api/get_api_documentation```

## Generate an API token
You can generate an API token through the Admin interface at Login to the Admin interface at `http://(your VPS IP):8010/admin`

> [!NOTE]  
> You don't have to create a user, you can use the admin account. However, if you wish to control an API key's permissions, you need to create a user and apply those permissions to the user and then generate an API key for the user.

### Create User

Create new User with permissions you wish for the API key to have.

1. Login to the Admin interface at ```http://(your VPS IP):8010/admin```
2. Click '+Add' next to users
3. Enter Username and Password and Click `Save and continue editing`
  * The password can be random and forgotten, SteamID not required.
4. Ensure that the account has the `Active` checkbox checked.
5. Provide Permission to User via Permissions
  * You can give specific permissions to each user via the Permissions Section or Groups.

### Create API Key

1. Login to the Admin interface at ```http://(your VPS IP):8010/admin```
2. Click `+Add` next to `Django API Keys`
> ![image](https://github.com/MarechJ/hll_rcon_tool/assets/345869/db80a036-192c-4a12-8a4f-08e67dfd2e29)
> [!IMPORTANT]  
> The next step the API key will be provided, make sure you copy this down and save it. You will not see it again.

3. Fill out API Details and click `Save`
  * Select the User for the API Key.
  * Add Notes (great for tracking API keys)
  > <img src="https://github.com/MarechJ/hll_rcon_tool/assets/345869/70a76404-c235-4c60-9e96-fe51c01e0014" width="500">

## Accessing CRCON API

You can access them through the various endpoints available at ```http://(your VPS IP):8010/api/``` most of which require authentication.

You must generate an API token through the [CRCON Admin interface](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Admin-panel).

## Curl Examples

### Get Current Map Rotation

```shell
curl https://(your VPS IP):8010/api/get_map_rotation -H "Authorization: Bearer <django-api-token>"
```

### Get Historical Logs

```shell
curl -X POST https://(your VPS IP):8010/api/get_historical_logs -H "Authorization: Bearer <django-api-token>" -d '{"log_type":"KILL", 
"limit":9999}'
```

### Get Game State (hll_seed_vip)

```
curl -X POST https://(your VPS IP):8010/api/get_gamestate -H "Authorization: Bearer <django-api-token>"
```

## Python Example

```
import requests

headers = {
    "Authorization": "bearer 12345678-your-api-token-123456789",
    "Connection": "keep-alive",
    "Content-Type": "application/json"
}

data_request={
    "player": "ThisGuy",
    "steam_id_64": "765611981123456952",
    "message": "test"
}

foo = requests.post("http://(your VPS IP):8010/api/do_message_player", data=json.dumps(data_request), headers=headers)
```

## API Browser Tools

* [Postman](https://www.postman.com/)

Example config in Postman :

![image](https://github.com/user-attachments/assets/08073dd8-1ea3-4ab4-babc-2b19792e4bb2)

![image](https://github.com/user-attachments/assets/21d21cc1-11cf-43bc-85c4-286efb34f934)

## CRCON API FAQ

### Why do some endpoints require POST versus GET (ie : `/api/get_map_rotation`) ?

From emathey on Discord :  
```
I believe it is currently coded to only accept POST requests because historically that's what it's accepted, on an unreleased branch it accepts both
```