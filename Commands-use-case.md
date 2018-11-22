## start
_command_: `/start`

_pvt_: if user is registered inside bot's database, it returns the user ID and a confirmation of successful registration; otherwise, if the user is not registered, it sends a reminder to start the bot inside a group in order to register the user correctly.

_group_: the bot stores user ID inside its database and sends a "welcome to the group" message. If the user already exists, the bot says the user was already stored. Each time a user sends /start, the bot also stores all the group administrators in the bot master array (see file `config/config.json`); that array is also cached for 15mins.

## help
_command_: `/help`

_pvt_: the bot sends a short explanation of all the commands available. The bot can recognize if this command is sent from an admin, so if that's the case, the message also features 2 buttons below the message to swap between user and admin help commands.

_group_: this command is intended for pvt-only usage so it won't work inside your group.

## dci
_command_: `/dci your-dci-number`

_pvt_: the bot sets your dci player number and saves it inside the database. If the user tries to insert an invalid dci number (which is, a non-numeric code) the bot replies that the command is wrong and reminds the usage; same thing happens if no dci number is specified after the command. In case of variations to the value previously inserted, just use this command again with the new number.

_group_: this command is intended for pvt-only usage so it won't work inside your group.

## arena
_command_: `/arena your-arena-nickname`

_pvt_: the bot sets your MTG:Arena nickname and saves it inside the database. All nicknames are valid because the value is stored as string, so you can also specify your challenge id. If the user doesn't pass any value, the bot replies that the command is wrong and reminds the correct usage. In case of variations to the value previously inserted, just use this command again with the new nickname.

_group_: this command is intended for pvt-only usage so it won't work inside your group.

## name
_command_: `/name your-name`

_pvt_: the bot sets your player name and saves it inside the database. This is the name the bot use to address the current player. All names are valid because the value is stored as string, so there are no bounds to the value (it can be numeric, alpha numeric, alpha only). If the user doesn't pass any value, the bot replies that the command is wrong and reminds the correct usage. In case of variations to the value previously inserted, just use this command again with the new name.

_group_: this command is intended for pvt-only usage so it won't work inside your group.

## searching cards
_command_: `[[card name]]`

_pvt, group_: search for one or up to four cards at once. Each card must be inside a double-squared bracket. Once the search is done, the bot sends a reply to the original message for each card found. If no card with target name is found, the bot reminds it with a message. The bot performs a fuzzy search so it will find a card even if the name is incomplete. As instance, `[[emrakul, the aeons]]` or `[[emrakul the eon torn]]` will both find `emrakul, the aeons torn`.
In the card picture description, the bot writes the average pricing (just to give the user a vague idea about how much his wallet will cry)for EU and US market, linking it to [cardmarket](https://www.cardmarket.com/it/Magic) or [tcgplayer](https://shop.tcgplayer.com/magic). It also appends all the formats in which the card is banned.

## searching rulings for a card
_command_: `((card name))`

_pvt, group_: search for one or up to four card rulings at once. Each card must be inside a double-round bracket. Once the search is done, the bot sends a reply to the original message for each card ruling found. If no rulings for a card with target name is found, the bot reminds it with a message. The bot performs a fuzzy search so it will find the card ruling even if the name is incomplete. As instance, `((emrakul, the aeons))` or `((emrakul the eon torn))` will both find rulings for `emrakul, the aeons torn`.