Without a doubt, the Menu DSL is one of the best things that KotlinBukkitAPI can help you. In this part of the Wiki we will look at it.

## Basic

```kotlin
fun Plugin.menu(
        displayName: String,
        lines: Int,
        cancelOnClick: Boolean = true,
        block: MenuDSL.() -> Unit
): MenuDSL
```

- `displayName` is the name in the Menu, this can be changed when the Menu renders to the Player.
- `cancelOnClick` if should cancel on player click on an item (commonly this will be always true).

```kotlin
val myMenu = menu("Servers", 4, true) {
  ...
}
```

```kotlin
fun MenuDSL.slot(
        line: Int,
        slot: Int,
        item: ItemStack?,
        block: SlotDSL.() -> Unit = {}
): SlotDSL 
```

- `line` is the inventory line of the slot
- `slot` is the slot of the line starting in **1 to 9**
- `item` the item to be displayed at this slot

```kotlin
val myMenu = menu("Servers", 4, true) {
  slot(2, 3, item(Material.TNT).displayName("§cFactions")) {
    ...
  }
  slot(2, 5, item(Material.GRASS).displayName("§aCreative")) {
    ...
  }
  slot(2, 7, item(Material.IRON_PICKAXE).displayName("§cPrision")) {
    ...
  }

  val coinsItem = item(Material.EMERALD) {
    displayName = "§2Network coins"
    lore = listOf(
      "  ",
      " §2Global coins: §b{global_coins}"
      " §2Prision coins: §b{prision_coins}
    )
  }
  slot(4, 5, coinsItem) {
    ...
  }
}
```

**RESULT**

![]()

## Listen players clicks

Let's ignore the coinsItem for a second just for the code be small in the examples.

```kotlin
typealias MenuPlayerSlotInteractEvent = MenuPlayerSlotInteract.() -> Unit

// class SlotDSL:
fun onClick(click: MenuPlayerSlotInteractEvent)

class MenuPlayerSlotInteract(
        menu: Menu<*>,
        override val slotPos: Int,
        override val slot: Slot,
        player: Player,
        inventory: Inventory,
        canceled: Boolean,
        val click: ClickType,
        val action: InventoryAction,
        val clicked: ItemStack?,
        val cursor: ItemStack?,
        val hotbarKey: Int
) : MenuPlayerInteract
```

- `slotPos` is the current slot post in the Menu
- `player` that is clicking in the Item
- `var canceled` if should cancel the Player pick the item (if you put in the Menu build `cancelOnClick` you don't need to change this value)
- `clicked` the current ItemStack that is in the Inventory.

```kotlin
val myMenu = menu("Servers", 4, true) {
  slot(2, 3, item(Material.TNT).displayName("§cFactions")) {
    onClick {
      player.msg("§eTeleporting to Factions server.")
      player.bungeecord.send("factions")
      close() // close the Menu
    }
  }
  slot(2, 5, item(Material.GRASS).displayName("§aCreative")) {
    onClick {
      player.msg("§eTeleporting to Creative server.")
      player.bungeecord.send("creative")
      close() // close the Menu
    }
  }
  slot(2, 7, item(Material.IRON_PICKAXE).displayName("§cPrision")) {
    onClick {
      player.msg("§eTeleporting to Prision server.")
      player.bungeecord.send("presion")
      close() // close the Menu
    }
  }
}
```

**RESULT**
![GIF HERE]()

**NOTE** that is not teleporting to Other server because I'm not using BungeeCord. If you want to know more about KotlinBukkitAPI BungeeCord extesions, check the [documentation](BungeeCord).

## Change item to a Player on open Menu

Note that in your **coins** menu item, he has variables that is not Global, it is values for the Player that is opening the menu too.

```kotlin
val coinsItem = item(Material.EMERALD) {
    displayName = "§2Network coins"
    lore = listOf(
            "  ",
            " §2Global coins: §b{global_coins}"
            " §2Prision coins: §b{prision_coins}
    )
}
slot(4, 5, coinsItem) {
    ...
}
```

- `{global_coins}`, `{prision_coins}`

We can use `onRender` to listen when the Slot is rendering to the Player (on open menu) and update the Item.

```kotlin
typealias MenuPlayerSlotRenderEvent = MenuPlayerSlotRender.() -> Unit

fun onRender(render: MenuPlayerSlotRenderEvent)

class MenuPlayerSlotRender(
        override val menu: Menu<*>,
        override val slotPos: Int,
        override val slot: Slot,
        override val player: Player,
        override val inventory: Inventory
) : MenuPlayerInventorySlot

interface MenuPlayerInventorySlot {
  var showingItem: ItemStack?
  
  ...
}
```

- `slotPos` is the current slot post in the Menu
- `player` that is clicking in the Item
- `showingItem` is the current ItemStack that is in the Player inventory.

```kotlin
val coinsItem = item(Material.EMERALD) {
  displayName = "§2Network coins"
  lore = listOf(
          "  ",
          " §2Global coins: §b{global_coins}"
          " §2Prision coins: §b{prision_coins}
  )
}
slot(4, 5, coinsItem) {
  onRender {
    showingItem?.meta<ItemMeta> {
      lore = lore.map {
        it.replace("{global_coins}", CoinsManager.getGlobalCoinsFormated(player))
        it.replace("{prision_coins}", CoinsManager.getPresionCoinsFormated(player))
      }
    }
  }
}
```

**RESULT**

![]()