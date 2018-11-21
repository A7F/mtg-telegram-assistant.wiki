This bot works with standard chat commands (those starting with "/", such as `/start`) and via inline mode. 

## Chat mode
| command | description | usage | pvt only? |
| ------- | ----------- | ----- | --------- |
| start | start the bot or get your telegram ID | `/start` | No |
| help | commands explainations | `/help` | Yes |
| dci | set current user dci number | `/dci` 12345678 | Yes |
| name | set current user name | `/name` John | Yes |
| arena | set current user MTG:Arena nickname | `/arena` Joy#25224 | Yes |
| `[[card]]` | search a card | `[[rift bolt]]` | No |
| ((card)) | search card rulings | ((rift bolt)) | No |

## Inline mode
You can summon this bot everywhere just by typing `@bot_username`. If you do it, the bot will send your player card.