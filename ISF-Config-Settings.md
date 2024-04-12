TODO (entire document): explain what are the defaults for each option when applicable

# `Items`
This section contains the one, or multiple items which the Item Shipment Framework will spawn into the ISF Mailbox.

```jsonc
"Items": [
    {
        "TemplateUUID": "..."
    },
    {
        "TemplateUUID": "..."
    }
]
```

## `TemplateUUID`
The `TemplateUUID`, also known as a "MapKey" in a RootTemplate file, is the Unique Identifier which tells the Item Shipment Framework what item or container to spawn into the game. Replace the three dots between quotes with your item's UUID/MapKey.

```jsonc
"TemplateUUID": "..."
```

## `Send`
This section of the config allows you to configure settings, which determine how the ISF sends the item listed in `TemplateUUID`.

### `Quantity`
Here, you can specify the amount of the item which you would like to spawn in.

```jsonc
"Quantity": 1 // Default is "1"
```

### `To`
This section features two main settings, **CampChest**, and **Host**. These settings determine where you would like to send users your items.

```jsonc
"To": {
    "CampChest": {
        "Player1Chest": true, // Default is "True" | Orange chest (Host in single-player, or the first player in multi-player)
        "Player2Chest": true, // Default is "True" | Green chest (Second player in multi-player)
        "Player3Chest": true, // Default is "True" | Pink chest (Third player in multi-player)
        "Player4Chest": true // Default is "True" | Blue chest (Fourth player in multi-player)
    },
    "Host": false // Default is "False"
}
```

##### `CampChest`
This setting, and its associated keys, determine which of the four camp chests you would like to send your items to. If these keys are set to `true`, the ISF will spawn your items into the associated chest. You may choose to send your items to all four of the chests if you would like to support multi-player, or none at all, if you would prefer to use the next option.

##### `Host`
If set to `true`, this setting will tell the ISF to spawn items directly into the host player's inventory.

"Host" represents the current character selected by the player. This could mean a character other than the Avatar selected during character creation. It also means the host of the current game session, even in single-player

This is useful if your items are required to be inside this player's inventory, however we encourage authors to only use this setting if absolutely necessary, as spawning items directly into player inventories could quickly cause them to become cluttered.

### `On`
This section tells the ISF when to try to spawn your item(s) into the game.

```jsonc
"On": {
    "SaveLoad": true, // Default is "True"
    "DayEnd": false // Default is "False"
}
```

##### `SaveLoad`
This setting attempts to spawn the item(s) in once the player has loaded into a save.

##### `DayEnd`
This setting attempts to spawn the item(s) in once the "Long Rest", or "End Day" buttons have been pressed by the player. 


### `NotifyPlayer`
If you want the player to receive a notification when your item is spawned into their inventory, set this variable to `true`.

```jsonc
"NotifyPlayer": true // Default is "True"
```

When set to `true`, the ISF will ping the camp chest, show an on-screen notification telling the player that an item has been added to their mailbox, and play a ping notification sound.


### `ItemExistence`
This section tells ISF whether to check if the item is currently inside the camp chests and player inventories. Each setting residing within it can be used together in conjunction with each other.

```jsonc
"ItemExistence": {
    "CampChest": {
        "Player1Chest": true, // Default is "True" | Orange chest (Host in single-player, or the first player in multi-player)
        "Player2Chest": true, // Default is "True" | Green chest (Second player in multi-player)
        "Player3Chest": true, // Default is "True" | Pink chest (Third player in multi-player)
        "Player4Chest": true // Default is "True" | Blue chest (Fourth player in multi-player)
    },
    "PartyMembers": {
        "ActiveParty": true, // Default is "True"
        "AtCamp": true // Default is "True"
    },
    "FrameworkCheck": true // Default is "True"
}
```

##### `CampChest`
If these variables are set to `true`, and your item is found in NONE of the specified camp chests, ISF will spawn your item where you have specified in the "To" section.

##### `ActiveParty`
Specifies whether to check on inventories of party the player's current party (includes player character).

##### `AtCamp`
Specifies whether to check on follower inventories while they are at camp, and not in your current party.

##### `FrameworkCheck`
When this variable is set to `true`, ISF will do an internal check whether it has already spawned your item into the game. It's advised not to rely solely on this, since users uninstalling ISF and then reinstalling it will cause this check to fail. Upon uninstallation, users must confirm that they are aware of this fact.

If this variable is set to `false`, then the ISF will not check if your item has already been sent before. Meaning that this item has the possibility of being spawned in multiple times.


### `PlayerProgression`
UNIMPLEMENTED: This section will be used in the future to check if the player has reached a certain level or act in the game before spawning your item.

```jsonc
"PlayerProgression": {
    "Level": 1, // Default is "1"
    "Act": 1 // Default is "1"
}
```

##### `Level`
If you want to check if the player has reached a certain level in the game before spawning your item, set this variable to the level you want to check for.

##### `Act`
If you want to check if the player has reached a certain act in the game before spawning your item, set this variable to the act number you want to check for.