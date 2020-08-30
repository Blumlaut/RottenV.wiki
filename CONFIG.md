## Main Configuration

Configuration is done in `config\config.lua` there various gameplay options can be configured, every option is documented in the file, best to just hop in and take a look!

## Changing/Adding Items

Items Can be changed in `shared\inventory\items.lua`.

Each item has its own id marked at the beginning of it with a comment

**Do not change the Order of the Items, that will cause problems Ingame, instead add new items at the bottom**


An example of a food item is:

```Lua
	{-- 15
		name = "Twinkie", -- Display Name 
		multipleCase = "Twinkies", -- Display Name, if it's Multiple
		hunger = 3.0, -- the amount of hunger it restores, from 0-100%
		thirst = 1.0, -- the amount of thirst it restores, from 0-100%
		health = 3, -- the amount of health it restores, in percent.
		spawnChance = 50, -- the "Chance" of finding it, this has no particular measurement, higher is more likely
		randomFinds = {2,3}, -- how many you can find from a single item drop.
		desc = "I hate coconut, not the taste, the consistency.", -- a short item description
		consumable = true, -- can you consume it?
		price = 3, -- the Price in the Stores
		stockAmount = {20,70}, -- the amount Stores have in stock of them, at any given time
	},
```


Items can be freely added, however, a database reset is recommended if Items are Removed.