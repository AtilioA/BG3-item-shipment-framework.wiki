## All Camp Clothes in the Camp Chest
Single Container and UUID, the simplest possible ISF integration.

## Debug Book in the Host's Inventory
uses host, spawns during the tutorial

## Infinite Health Potions
uses host, infinitely spawning items, no framework check, checks inventories

## Infinite Supply Packs
This mod spawns a Heavy Supply Pack in the Host's inventory any time the ISF recognizes the player has none. It utilizes two main features of the ISF's Config file to do so. The **DayEnd**, and **FrameworkCheck** variables.

By setting **DayEnd** to `true`, it tells the framework to attempt to spawn in the Heavy Supply Pack after the player has ended the day (but before they have actually Long Rested).

By setting **FrameworkCheck** to `false`, the mod tells the framework not to verify if the Heavy Supply Pack has been shipped before, which allows it to be spawned an infinite amount of times.

```jsonc
{
  "FileVersion": 1,
  "Items": [
    {
      "TemplateUUID": "a24a2ca2-a213-424c-833d-47c79934c0ce", // UUID for the Heavy Supply Pack.
      "Send": {
        "To": {
          "CampChest": { // All camp chest spawning is disabled, as I do not want the packs to spawn into them.
            "Player1Chest": false,
            "Player2Chest": false,
            "Player3Chest": false,
            "Player4Chest": false
          },
          "Host": true // Heavy Supply Packs will only spawn into the host's inventory.
        },
        "On": {
          "DayEnd": true // The supplies will spawn in as soon the ISF recognizes that there are no Heavy Supply Packs in the player's inventory, and after the player has ended the day.
        },
        "NotifyPlayer": false, // The player will not be notified when new supplies have been added to their inventory.
        "Check": {
          "ItemExistence": {
            "FrameworkCheck": false // FrameworkCheck disabled, so the Heavy Supply Packs can spawn an infinite amount of times.
          }
        }
      }
    }
  ]
}
```