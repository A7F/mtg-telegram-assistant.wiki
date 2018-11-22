Because this progect is still in a work in progress stage, nothing is definitive and everything can be subject to changes. However, here is a quick description of what each field in config.json file does:

| Field | Description | Working? |
| ----- | ----------- | -------- |
| token | bot token, an alpha numeric string which uniquely identifies your bot | Yes |
| master | integer array, stores all the user IDs allowed as bot administrators | Yes |
| locale | bot language | No |
| path | database filepath | Yes |

Follows further explanations on those fields.

* **token**: as I said, it's a unique identifier for your bot so this field is required in order to properly start the bot; ask [BotFather](https://telegram.me/BotFather) to get one!

* **master**: in order to make things easier, this field is auto filled by the bot itself depending on which user you set as group administrator, so there's no need to edit it manually. Each time somebody uses command `/start` in a group, the bot proceeds indexing the group admins and put their ids in that array. Easy peasy.

* **locale**: set on "EN" (=English) by default, allows you to translate the bot strings into selected language. I still have not implemented it because it's one of those things supposed to be done when the project is over.

* **path**: filepath to this bot's database. You can leave it as-is, or you can specify another path. Mind that if you change it once the database is already created, if the bot doesn't find the database in the new path, it will proceed to create a new one.