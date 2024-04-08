## Item Shipment Framework Config Settings

### Quantity
Here, you can specify the amount of the item which you would like to spawn in.

### To
This section features two main settings, **CampChest**, and **Host**. These settings determine where you would like to send users your items.

#### CampChest
This setting, and its associated keys, determine which of the four camp chests you would like to send your items to. If these keys are set to `True`, the ISF will spawn your items into the associated chest. You may choose to send your items to all four of the chests if you would like to support multi-player, or none at all, if you would prefer to use the next option.

#### Host
If set to `True`, it will tell the ISF to spawn items directly into the host player's inventory. This is useful if your items are required to be inside this player's inventory, however we encourage authors to only use this setting if absolutely necessary, as spawning items directly into player inventories could quickly cause them to become cluttered.

### On
This section tells the ISF when to try to spawn your item into the game.

#### SaveLoad
If you would like to attempt to spawn in your item(s) as soon as the player loads into a save, set **SaveLoad** to `True`.

#### DayEnd
If you would like to attempt to spawn in your item(s) as soon the player ends the day (when the game transitions from daytime to night, but before long resting), set **DayEnd** to `True`.
