Because this progect is still in a work in progress stage, nothing is definitive and everything can be subject to changes. However, here is a quick description of what each field in config.json file does:

| Field | Description | Working? |
| ----- | ----------- | -------- |
| token | bot token, an alpha numeric string which uniquely identifies your bot | Yes |
| master | integer array, stores all the user IDs allowed as bot administrators | Yes |
| locale | bot language | No |
| path | database filepath | Yes |
| rss | a set of destination links to read rss feeds from | Yes |

Follows further explanations on those fields.

* **token**: as I said, it's a unique identifier for your bot so this field is required in order to properly start the bot; ask [BotFather](https://telegram.me/BotFather) to get one!

* **master**: in order to make things easier, this field is auto filled by the bot itself depending on which user you set as group administrator, so there's no need to edit it manually. Each time somebody uses command `/start` in a group, the bot proceeds indexing the group admins and put their ids in that array. Easy peasy.

* **locale**: set on "EN" (=English) by default, allows you to translate the bot strings into selected language. I still have not implemented it because it's one of those things supposed to be done when the project is over.

* **path**: filepath to this bot's database. You can leave it as-is, or you can specify another path. Mind that if you change it once the database is already created, if the bot doesn't find the database in the new path, it will proceed to create a new one.

* **rss**: this is a set of links that you may want to get rss news from. It has a `poll_time` field which defines how many seconds it should wait before checking the rss feeds again, and also a `limit` field which tells the bot how many fresh news you want - this is useful especially if you have multiple rss sources and you don't want to flood the group. Feel free to change it, but I strongly suggest you to keep it as low as possible. An example: suppose site A usually writes 2 new articles per 1 hour, but you have the poll timer set to 3 hours instead. From the last check, you will have 6 pending new posts to read but the limit that you set to 2 makes the bot send only the 2 newest posts site A made, instead. 