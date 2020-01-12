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