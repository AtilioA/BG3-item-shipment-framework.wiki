## Quickstart

To get your mod up and running with ISF, you can drag and drop its main folder inside [this website](https://bg3-isf-config-generator.vercel.app/). This bespoke tool will parse the contents of the mod folder and generate an ISF configuration JSON file based on your mod's contents:

1. **Drag and drop your mod folder onto [the website](https://bg3-isf-config-generator.vercel.app/)**. Alternatively, you can copy and paste it.
2. **Click "Save ISF JSON"** to download the generated file.
3. **Place the JSON file alongside your mod's meta.lsx**.

**That's it!** With this tool, you can easily generate the necessary ISF configuration for your Baldur's Gate 3 mod. Now, **please, review the generated JSON file**
and **make sure it's correct and fits your mod's needs**.

---

> [!NOTE]
> **Items listed**: The generated JSON will include all the items in your mod that are not part of a treasure table other than the Tutorial Chest one.
>
> This means that, if you have an item Barbarian Clothes inside a treasure table T for a custom Chest container, the custom container will be included in the JSON, but the standalone item Barbarian Clothes will not.
> This is because Barbarian Clothes is part of the treasure table T for your custom container, and including it in the JSON would ultimately produce duplicates. You can of course manually add it back to the JSON if you want to.

> [!IMPORTANT]
> **Default settings**: the default settings, used by this generated JSON, will:
> - Send a single copy of each item to all four mailboxes, and none directly to the host's inventory.
> - Verify if an item exists in the player's inventory, mailboxes, and perform an internal ISF check using ModVars.
