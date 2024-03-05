# Table of Contents

- [Table of Contents](#table-of-contents)
- [Log Line Webhooks](#log-line-webhooks)
- [Examples](#examples)
  * [Single Channel](#single-channel)
  * [Specify Multiple Channels and Types](#specify-multiple-channels-and-types)

# Log Line Webhooks

# Examples
## Single Channel
```
{
  "webhooks": [
    {
      "log_types": [
        "MATCH ENDED",
        "ADMIN PERMA BANNED",
        "ADMIN BANNED",
        "TK AUTO KICKED"
      ],
      "webhook": {
        "url": "https://discord.com/api/webhooks/<unique-webhook-url>",
        "user_mentions": [],
        "role_mentions": []
      }
    }
  ]
}
```
## Specify Multiple Channels and Types
```
[{
    "webhooks": [
        {
            "log_types": [
                "ADMIN",
                "ADMIN ANTI-CHEAT",
                "ADMIN BANNED",
                "ADMIN KICKED",
                "ADMIN MISC",
                "ADMIN MISC",
                "TK AUTO",
                "TK AUTO BANNED",
                "TK AUTO KICKED",
                "VOTE STARTED",
                "VOTE PASSED"
            ],
            "webhook": {
                "url": "https://discord.com/api/webhooks/<unique-webhook-url>",
                "user_mentions": [],
                "role_mentions": []
            }
        }
    ],
  "webhooks": [
    {
      "log_types": [
        "ADMIN PERMA BANNED"
      ],
      "webhook": {
        "url": "https://discord.com/api/webhooks/<unique-webhook-url>",
        "user_mentions": [],
        "role_mentions": []
      }      
    }
  ]
}](https://github.com/MarechJ/hll_rcon_tool)
```
