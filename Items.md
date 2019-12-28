All ItemStack extensions you can find on [ExItemStack.kt](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/core/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/extensions/ExItemStack.kt).

## Item builder

```kotlin
fun item(
        material: Material,
        amount: Int = 1,
        data: Short = 0,
        meta: ItemMeta.() -> Unit = {}
): ItemStack

// usage
val myItem = item(Material.DIAMOND, 64)
val myItem2 = item(Material.DIRT, data = 2)
```

## Items extensions

### Material

```kotlin
fun Material.asItemStack(
        amount: Int = 1,
        data: Short = 0,
        meta: ItemMeta.() -> Unit = {}
): ItemStack

//usage
val item = Material.DIAMOND.asItemStack()
```

--------

```kotlin
fun Material.asMaterialData(data: Byte = 0): MaterialData

//usage
val materialData = Material.WOOL.asMaterialData(5)
```

### ItemMeta builder

Kotlin has some features that help us never use ItemBuilders again, extension functions is one, because when can just add any function to the [ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html). Other one is "build blocks" like [apply](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/apply.html) and [with](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/with.html).

Currently, the KotlinBukkitAPI does not add extensions like normal ItemBuilder in Java, I believe that you should use *native* ItemStack functions and properties, but sometimes this is painful, like [ItemMeta](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/ItemMeta.html).

```kotlin
fun <T : ItemMeta> ItemStack.meta(
        block: T.() -> Unit
): ItemStack

// usage

val myItem = item(Material.DIAMOND).apply {
  meta<ItemMeta> {
    displayName = "${ChatColor.BLUE}Gem"
  }
}
val myItem2 = item(Material.ENCHANTED_BOOK).meta<EnchantmentStorageMeta> {
  displayName = "The powerful BOOK"
  addStoredEnchant(Enchantment.DAMAGE_ALL, 10, true)
}
```

For the second Item the KotlinBukkitAPI was other builder called `metadataItem`

```kotlin
fun <T : ItemMeta> metadataItem(
        material: Material,
        amount: Int = 1,
        data: Short = 0,
        meta: T.() -> Unit
): ItemStack

// usage

val myItem2 = metadataItem<EnchantmentStorageMeta>(Material.ENCHANTED_BOOK) {
  displayName = "The powerful BOOK"
  addStoredEnchant(Enchantment.DAMAGE_ALL, 10, true)
}
```