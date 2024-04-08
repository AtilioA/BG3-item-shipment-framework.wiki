## Quantity
Here, you can specify the amount of the item which you would like to spawn in.

***

## To
This section features two main settings, **CampChest**, and **Host**. These settings determine where you would like to send users your items.

### CampChest
This setting, and its associated keys, determine which of the four camp chests you would like to send your items to. If these keys are set to `True`, the ISF will spawn your items into the associated chest. You may choose to send your items to all four of the chests if you would like to support multi-player, or none at all, if you would prefer to use the next option.

### Host
If set to `True`, it will tell the ISF to spawn items directly into the host player's inventory. This is useful if your items are required to be inside this player's inventory, however we encourage authors to only use this setting if absolutely necessary, as spawning items directly into player inventories could quickly cause them to become cluttered.

***

## On
This section tells the ISF when to try to spawn your item into the game.

### SaveLoad
If you would like to attempt to spawn in your item(s) as soon as the player loads into a save, set **SaveLoad** to `True`.

### DayEnd
If you would like to attempt to spawn in your item(s) as soon the player ends the day (when the game transitions from daytime to night, but before long resting), set **DayEnd** to `True`.

***

## NotifyPlayer
If you want the player to receive a notification when your item is spawned into their inventory, set this variable to `True`.

***

## ItemExistence
This section tells ISF whether to check if the item is currently inside the camp chests and player inventories. Each setting residing within it can be used together in conjunction with each other.

### CampChest
If these variables are set to `true`, and your item is found in NONE of the specified camp chests, ISF will spawn your item where you have specified in the "To" section.

### PartyMembers
If these variables are set to `true`, and your item is found in NONE of the specified inventories, ISF will spawn your item where you have specified in the "To" section.

### FrameworkCheck
When this variable is set to `true`, ISF will do an internal check whether it has already spawned your item into the game. It's advised not to rely solely on this, since users uninstalling ISF and then reinstalling it will cause this check to fail. Upon uninstallation, users must confirm that they are aware of this fact.

If this variable is set to `false`, then the ISF will not check if your item has already been sent before. Meaning that this item has the possibility of being spawned in multiple times.

***

## PlayerProgression
UNIMPLEMENTED: This section will be used in the future to check if the player has reached a certain level or act in the game before spawning your item.

### Level
If you want to check if the player has reached a certain level in the game before spawning your item, set this variable to the level you want to check for.

### Act
If you want to check if the player has reached a certain act in the game before spawning your item, set this variable to the act number you want to check for.