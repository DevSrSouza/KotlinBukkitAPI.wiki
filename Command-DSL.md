In this section we will learn how to make commands much IZI using KotlinBukkitAPI. You can see all the code [here](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt)

Starting with the most basic command DSL, the [simpleCommand](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt#L23)
```kotlin
fun Plugin.simpleCommand(name: String, vararg aliases: String = arrayOf(),
                  description: String = "",
                  plugin: Plugin = KotlinBukkitAPI.INSTANCE,
                  block: ExecutorBlock) = command(name, plugin)
```

Sample of usage
```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*

simpleCommand("hello") {
    sender.sendMessage("world!")
}
```

"I try it and doesn't work", simpleCommand like other things in the API need your plugin instance to be register and in this page we'll not use the instance every single time and I courage you to use the simpleCommand in a extension function of your plugin.

```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*

fun YourPluginMain.registerCommands() {
    simpleCommand("hello") {
        sender.sendMessage("world!")
    }
}
```

Okay, this is easy but you maybe ask yourself **HOW**<br>
And I will try to show you how this works.

First, let's take a look at [ExecutorBlock](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt#L14)
```kotlin
typealias ExecutorBlock = Executor<CommandSender>.() -> Unit
```
The function receiver is a [Executor](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt#L72)
```kotlin
class Executor<E : CommandSender>(val sender: E,
                                  val label: String,
                                  val args: Array<out String>)
```
And maybe simpleCommand has much sense to you right now. (if doesn't, maybe help look how [function types](https://kotlinlang.org/docs/reference/lambdas.html) work in Kotlin and maybe [type-safe builders](https://kotlinlang.org/docs/reference/type-safe-builders.html) can help too)

Now let's deepen inside of Executor Block and make a command with arguments<br>
Simple give diamond command sample
```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*
import br.com.devsrsouza.kotlinbukkitapi.extensions.text.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*
import br.com.devsrsouza.kotlinbukkitapi.utils.whenErrorNull

simpleCommand("giveDiamond") { // /giveDiamond [player] [amount] [item name]
    val arg0 = args.getOrNull(0)
    val arg1 = args.getOrNull(1)
    val arg2 = runCatching { args.sliceArray(2..args.size) }.getOrNull()?.joinToString()
    if(arg0 != null && arg1 != null && arg2 != null) {
        val player = Bukkit.getPlayerExact(arg0)
        if(player != null) {
            val amount = arg1.toIntOrNull()
            if (amount != null) {
                val item = ItemStack(Material.DIAMOND, amount).meta<ItemMeta> {
                    displayName = +arg2 // the plus operator is from Text utils, he translate '&' code
                }
                player.inventory.addItem(item)
                sender.sendMessage("Item gived to the player ${player.name}")
            } else {
                sender.sendMessage("Amount number format")
            }
        } else {
            sender.sendMessage("Player not online")
        }
    } else {
        sender.sendMessage("Usage format: /give [player] [amount] [item name]")
    }
}
```

This looks normal, right? but we can do much better removing this ifs with [CommandException](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt#L19)

------

#### CommandException

```kotlin
class CommandException(val senderMessage: BaseComponent? = null, val execute: () -> Unit = {})
```
This exception is treated by the API. She can receive a message to send the CommandSender and a lambda block that is execute too.

She can help us removing a couple ifs from the previous code
```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*
import br.com.devsrsouza.kotlinbukkitapi.extensions.text.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*
import br.com.devsrsouza.kotlinbukkitapi.utils.whenErrorNull

simpleCommand("giveDiamond") { // /giveDiamond [player] [amount] [item name]
    val usageFormat = CommandException("Usage format: /giveDiamond [player] [amount] [item name]".asText())
    val player = (args.getOrNull(0) ?: throw usageFormat)
            .let { Bukkit.getPlayerExact(it) } ?: throw CommandException("Player not online".asText())
    val amount = (args.getOrNull(1) ?: throw usageFormat)
            .run { toIntOrNull() } ?: throw CommandException("Amount number format")
    val arg2 = runCatching { args.sliceArray(2..args.size) }.getOrNull()?.joinToString() ?: throw  usageFormat

    val item = ItemStack(Material.DIAMOND, amount).meta<ItemMeta> {
        displayName = +arg2 // the plus operator is from Text utils, he translate '&' code
    }
    player.inventory.addItem(item)
    sender.sendMessage("Item gived to the player ${player.name}")
}
```
Much easy, right? the [Elvis Operator](https://kotlinlang.org/docs/reference/null-safety.html#elvis-operator) help a lot

Now we know the CommandException class, but we can throw CommandException with a small method called **exception**
```kotlin
simpleCommand("giveDiamond") { // /giveDiamond [player] [amount] [item name]
    val usageFormat = "Usage format: /giveDiamond [player] [amount] [item name]".asText()
    val player = (args.getOrNull(0) ?: exception(usageFormat))
            .let { Bukkit.getPlayerExact(it) } ?: exception("Player not online".asText())
    val amount = (args.getOrNull(1) ?: exception(usageFormat))
            .run { toIntOrNull() } ?: exception("Amount number format")
    val arg2 = whenErrorNull { args.sliceArray(2..args.size) }?.joinToString() ?: exception(usageFormat)

    val item = ItemStack(Material.DIAMOND, amount).meta<ItemMeta> {
        displayName = +arg2 // the plus operator is from Text utils, he translate '&' code
    }
    player.inventory.addItem(item)
    sender.sendMessage("Item gived to the player ${player.name}")
}
```

Okay, but this is not the easiest way to work with arguments, KotlinBukkitAPI can help you with that too

------

#### Arguments

In your commands every time we need to use arguments passed by player, and KotlinBukkitAPI can help you with that too.

We already know who arguments work without KotlinBukkitAPI and with CommandException is very good. Now we will see the arguments that KotlinBukkitAPI was to help your commands.
```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.arguments.*
import br.com.devsrsouza.kotlinbukkitapi.extensions.text.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*
import br.com.devsrsouza.kotlinbukkitapi.utils.whenErrorNull

simpleCommand("give") { // /give [player] [item] [amount] [item name]
    val usageFormat = "Usage format: /give [player] [item] [amount] [item name]".color(ChatColor.RED)

    val player = player(0, usageFormat, "Player not online".color(ChatColor.RED))
    val amount = int(2, usageFormat, "Amount number format".color(ChatColor.RED))
    val name = runCatching { args.sliceArray(3..args.size) }.getOrNull()
            ?.joinToString() ?: throw  CommandException(usageFormat)
    val item = materialData(1, usageFormat).toItemStack(amount).meta<ItemMeta> {
        displayName = +name // the plus operator is from Text utils, he translate '&' code
    }

    player.inventory.addItem(item)
}
```
We just build a great give command with 13 lines. Now we need understand what is happening here.

Starting with [``player(0, usageFormat, "Player not online".color(ChatColor.RED))`` extension](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/arguments/Player.kt#L18)
```kotlin
val PLAYER_MISSING_PARAMETER = "Missing player parameter!".color(ChatColor.RED)
val PLAYER_NOT_ONLINE = "The player specified is not online.".color(ChatColor.RED)

fun Executor<*>.player(
        index: Int,
        argMissing: BaseComponent = PLAYER_MISSING_PARAMETER,
        notOnline: BaseComponent = PLAYER_NOT_ONLINE
): Player
```
As you can see, player is a extension of Executor, with have 3 arguments, which the first parameter is the index in the args array from Executor and the other 2 parameters is message errors.

##### Important things about arguments
 - Always the arguments will start with the indexes.
 - Always will be argMissin parameter because we is the parameter when cant find the index on args array.
 - Always will have default message for you.

Knowing this things, let's look others arguments usage<br>
[``int(2, usageFormat, "Amount number format".color(ChatColor.RED))``](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/arguments/Primitives.kt#L16)
```kotlin
val MISSING_NUMBER_PARAMETER = "Missing a number argument.".color(ChatColor.RED)
val NUMBER_FORMAT = "The parameter needs online numbers.".color(ChatColor.RED)

fun Executor<*>.int(
        index: Int,
        argMissing: BaseComponent = MISSING_NUMBER_PARAMETER,
        numberFormat: BaseComponent = NUMBER_FORMAT
): Int
```
[``materialData(1, usageFormat)``](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/arguments/Item.kt#L45)
```kotlin
val MATERIAL_NOT_FOUND = "The item specified not found.".color(ChatColor.RED)
val MATERIAL_MISSING_PARAMETER = "Missing item argument.".color(ChatColor.RED)
val DATA_FORMAT = "The item data need be in number.".color(ChatColor.RED)

fun Executor<*>.materialData(
        index: Int,
        argMissing: BaseComponent = MATERIAL_MISSING_PARAMETER,
        notFound: BaseComponent = MATERIAL_NOT_FOUND,
        dataFormat: BaseComponent = DATA_FORMAT
): MaterialData
```
As you can see, all arguments need index and has the messages defaults :D

You can see all the already done arguments in this [package](https://github.com/DevSrSouza/KotlinBukkitAPI/tree/master/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/arguments)

##### Optional NEW

Maybe you want an optional argument and this is impossible because when is missing the index on the args array from the Executor, the argument throw a CommandExeception. Thinking about this, the API has the optional extension for your arguments.

```kotlin
inline fun <T> Executor<*>.optional(block: () -> T): T?
```

Okay, how this works maybe you asking yourself now, I will try explain. The CommandExeception has a boolean property especially for arguments when the args array don't have the specified index, with this, the optional try to capture ONLY CommandExeception and get the property, if is true, he returns null, if is false, he throw again the same exception.

If you don't understand how this works yet, don't worry, is easy to use.

```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.arguments.*
import br.com.devsrsouza.kotlinbukkitapi.extensions.text.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*

simpleCommand("give") { // /give [player] [item] [optional: amount]
    val usageFormat = "Usage format: /give [player] [item] [optional: amount]".color(ChatColor.RED)

    val player = player(0, usageFormat, "Player not online".color(ChatColor.RED))
    val amount = optional { int(2, numberFormat = "Amount number format".color(ChatColor.RED)) } ?: 1
    val item = materialData(1, usageFormat).toItemStack(amount)

    player.inventory.addItem(item)
}
```
We can see that is no more needed on optional block the argMissing translation, because he never will be throw to the player, but if the player pass the number and the format is wrong, than a CommandExecepion will be throwable.

##### Array NEW

-------

#### "Complex" command

Now that we have learnt the ``simpleCommand`` we need to do a step forward in the API.

Until now, your command won't check if the sender is a Player or if the sender has enough permission to perform the command (we haven't added a permission to the command), with simpleCommand you will need to add 2 if statments to your code, like this:

```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.arguments.*
import br.com.devsrsouza.kotlinbukkitapi.extensions.text.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.item.*

simpleCommand("give") { // /give [player] [item] [optional: amount]
    if (sender.hasPermission("yourplugin.cmd.give") {
        if(sender is Player) {
            val usageFormat = "Usage format: /give [player] [item] [optional: amount]".color(ChatColor.RED)

            val player = player(0, usageFormat, "Player not online".color(ChatColor.RED))
            val amount = optional { int(2, numberFormat = "Amount number format".color(ChatColor.RED)) } ?: 1
            val item = materialData(1, usageFormat).toItemStack(amount)

            player.inventory.addItem(item)
        } else sender.msg("This command can be accessed only in game".color(ChatColor.RED))
    } else sender.msg("You don't have access to this command".color(ChatColor.RED))
}
```

But how can we create a command with subcommands in it, like the one below?

| Command | Permission | Sender |
| ---- | --------- | ------ |
| /home set [name] | home.set | Player |
| /home tp/teleport [name] | home.tp | Player |
| /home remove [name] | home.remove | Player
| /home config maxhomes [count] | home.config.maxhomes | Player/Console |

```kotlin
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.*
import br.com.devsrsouza.kotlinbukkitapi.dsl.command.arguments.*
import br.com.devsrsouza.kotlinbukkitapi.extensions.text.*

simpleCommand("home") {
    val permissionBase = "home"

    val help = textOf("""
                /home set [name] -> set a home
                /home tp/teleport [name] -> teleport to a home
                /home remove [name] -> remove a home
                /home config maxhomes [count] -> set max homes perm player
            """.trimIndent())
    val noPermission = "You don't have access to this command.".color(ChatColor.RED)
    val onlyInGame = "This command can be accessed only in game".color(ChatColor.RED)

    fun CommandSender.checkPermission(permission: String) {
        if (!hasPermission("$permissionBase.$permission"))
            exception(noPermission)
    }

    val player = sender as? Player

    val arg0 = string(0, help).toLowerCase()

    when(arg0) {
        "set" -> {
            sender.checkPermission("set")
            if(player != null) {
                val name = string(1, "Missing home name parameter".color(ChatColor.RED))
                // SET the home here
            } else sender.msg(onlyInGame)
        }
        "tp", "teleport" -> {
            sender.checkPermission("tp")
            if(player != null) {
                val name = string(1, "Missing home name parameter".color(ChatColor.RED))
                // teleport to home here
            } else sender.msg(onlyInGame)
        }
        "remove" -> {
            sender.checkPermission("set")
            if(player != null) {
                val name = string(1, "Missing home name parameter".color(ChatColor.RED))
                // remove the home here
            } else sender.msg(onlyInGame)
        }
        "config" -> {
            val arg1 = string(1, help).toLowerCase()
            when(arg1) {
                "maxhomes" -> {
                    sender.checkPermission("config.maxhomes")
                    val maxHomes = int(2, "Missing max homes parameter".color(ChatColor.RED))
                    // set the max homes configuration here
                }
                else -> exception(help)
            }
        }
        else -> exception(help)
    }
}
```

The simpleCommand won't help us too much, right?

Now I introduce you the ``command`` dsl, the "Complex" command