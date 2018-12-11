### Items extensions

Here we will have a look at the items extensions and a couple of ideas to build a [ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html)(no more ItemBuilders :D)

You can see all methods on [ItemStackDSL](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/ItemStackDSL.kt).

-------

Okay, let's take a look in how this can help us.

First we will start doing a ItemStack "like java"
```kotlin
val item = ItemStack(Material.DIAMOND)
item.amount = 5
val meta = item.itemMeta
meta.displayName =  "${ChatColor.RED}Gem"
meta.lore = listOf("${ChatColor.AQUA}Poseidon Soul")
meta.addEnchant(Enchantment.DURABILITY, 1, true)
meta.addItemFlags(ItemFlag.HIDE_ENCHANTS)
item.itemMeta = meta
```
This is normal code, if you start now with kotlin probably you doing something like that, but we can do much better using [apply](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/apply.html) block.
```kotlin
val item = ItemStack(Material.DIAMOND).apply {
    amount = 5
    itemMeta = itemMeta.apply {
        displayName =  "${ChatColor.RED}Gem"
        lore = listOf("${ChatColor.AQUA}Poseidon Soul")
        addEnchant(Enchantment.DURABILITY, 1, true)
        addItemFlags(ItemFlag.HIDE_ENCHANTS)
    }
}
```
We can forward using a [EnchantmentStorageMeta](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/EnchantmentStorageMeta.html)
```kotlin
val item = ItemStack(Material.ENCHANTED_BOOK).apply {
    amount = 5
    itemMeta = (itemMeta as? EnchantmentStorageMeta)?.apply {
        displayName =  "${ChatColor.RED}Power"
        addStoredEnchant(Enchantment.DAMAGE_ALL, 10, true)
    } ?: itemMeta // return the old meta if itemMeta is not a EnchantmentStorageMeta
}

```
We can see that regular Kotlin can help us A LOT build a ItemStack #NoMoreItemBuilder.
Now, let's talk about where KotlinBukkitAPI can help us.
The API have a extension on ItemStack to work with ItemMeta called [**meta**](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/ItemStackDSL.kt#L18)
```kotlin
inline fun <T : ItemMeta> ItemStack.meta(block: T.() -> Unit) = apply {
    itemMeta = (itemMeta as? T)?.apply(block) ?: itemMeta
}
```
Like apply, forEach and others, meta is a [inline function](https://kotlinlang.org/docs/reference/inline-functions.html)
I will show two sample of usage
```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*

val item = ItemStack(Material.DIAMOND).apply {
    amount = 5
    meta<ItemMeta> {
        displayName =  "${ChatColor.RED}Gem"
        lore = listOf("${ChatColor.AQUA}Poseidon Soul")
        addEnchant(Enchantment.DURABILITY, 1, true)
        addItemFlags(ItemFlag.HIDE_ENCHANTS)
    }
}
```

```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*

val item = ItemStack(Material.ENCHANTED_BOOK).apply {
    amount = 5
    meta<EnchantmentStorageMeta> {
        displayName =  "${ChatColor.RED}Power"
        addStoredEnchant(Enchantment.DAMAGE_ALL, 10, true) // this method contains just in EnchantmentStorageMeta
    }
}
```
And if you just change the Display Name of the item
```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*

val item = ItemStack(Material.DIAMOND_SWORD).meta<ItemMeta> { displayName = "${ChatColor.AQUA}Poseidon Sword"}
```

Others extentions

[``Material.asItemStack(amount: Int = 1, data: Short = 0)``](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/ItemStackDSL.kt#L22)
```kotlin
val item = Material.DIAMOND.asItemStack()
```
[``Material.asMaterialData(data: Byte = 0)``](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/ItemStackDSL.kt#L23)
```kotlin
val materialData = Material.WOOL.asMaterialData(5)
val item = materialData.toItemStack(1)
```

