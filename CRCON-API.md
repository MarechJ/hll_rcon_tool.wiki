# Table of Contents
- [Table of Contents](#table-of-contents)
- [CRCON API](#crcon-api)
  * [CRCON API Endpoint Documentation](#crcon-api-endpoint-documentation)
- [Accessing CRCON API](#accessing-crcon-api)
  * [Curl Example](#curl-example)
  * [Python Example](#python-example)
- [API Browser Tools](#api-browser-tools)

# CRCON API
There is an API for CRCON available at ```http://127.0.0.1:8081/api/```

## CRCON API Endpoint Documentation
You'll find a list of endpoints and related documentation at ```[http://yourcrconip:port](http://127.0.0.1:8081)/api/get_api_documentation```

# Accessing CRCON API
You can access them through the various endpoints available at ```[http://yourcrconip:port](http://127.0.0.1:8081)/api/``` most of which require authentication.

You must generate an API token through the [CRCON Admin interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Admin-Interface).

## Curl Example
curl https://127.0.0.1:8081/api/get_map_rotation -H "Authorization: Bearer <django-api-token>"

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

foo = requests.post("http://yourrconip:8010/api/do_message_player", data=json.dumps(data_request), headers=headers)
```

# API Browser Tools
* [Postman](https://www.postman.com/)

# CRCON API FAQ
## Why do some endpoints require POST versus GET (eg. /api/get_map_rotation)?

From emathey on Discord
```
I believe it is currently coded to only accept POST requests because historically that's what it's accepted, on an unreleased branch it accepts both
```