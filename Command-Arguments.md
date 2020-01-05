## What is Arguments

Arguments is an extension function for [Executor](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/core/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt#L64) that parsers the arguments in the command.

It's important you read [Command Fail](Command-Fail) first because the Arguments Extensions works with it.

```kotlin
val MISSING_STRING_PARAMETER = "Missing a word argument.".color(ChatColor.RED)

fun Executor<*>.string(
        index: Int,
        argMissing: BaseComponent = MISSING_STRING_PARAMETER
): String = args.getOrNull(index) ?: throw CommandFailException(argMissing, true)
```

- `index` is argument position that the player should inform (start in zero, like `args` array)
- `argMissing` is the message to send the Player/Console if the argument was not informed in the command.

**Usage**

```kotlin
// /createClan CLAN_NAME CLAN_TAG
myPlugin.simpleCommand("createClan") { 
  val clanName = string(0)
  val clanTag = string(1)

  MyClanManager.createClan(sender as Player, clanName, clanTag)
}
```

### More useful Arguments

##### Player

```kotlin
val PLAYER_MISSING_PARAMETER = "Missing a player argument!".color(ChatColor.RED)
val PLAYER_NOT_ONLINE = "The player specified is not online.".color(ChatColor.RED)

// returns a [Player] or null if the player is not online.
fun Executor<*>.playerOrNull(
        index: Int,
        argMissing: BaseComponent = PLAYER_MISSING_PARAMETER
): Player?

fun Executor<*>.player(
        index: Int,
        argMissing: BaseComponent = PLAYER_MISSING_PARAMETER,
        notOnline: BaseComponent = PLAYER_NOT_ONLINE
): Player
```

**Example**

```kotlin
// /isOnline PLAYER_NAME
myPlugin.simpleCommand("isOnline") {
  val target: Player? = playerOrNull(index = 0)

  if(target != null) {
    sender.msg("This player is online")
  } else {
    sender.msg("This player is offline")
  }
}
```

###### Int

```kotlin
val MISSING_NUMBER_PARAMETER = "Missing a number argument.".color(ChatColor.RED)
val NUMBER_FORMAT = "The parameter needs only numbers.".color(ChatColor.RED)

// Returns [Int] or null if was not able to parse to Int.
fun Executor<*>.intOrNull(
        index: Int,
        argMissing: BaseComponent = MISSING_NUMBER_PARAMETER
): Int? = string(index, argMissing).toIntOrNull()

fun Executor<*>.int(
        index: Int,
        argMissing: BaseComponent = MISSING_NUMBER_PARAMETER,
        numberFormat: BaseComponent = NUMBER_FORMAT
): Int = intOrNull(index, argMissing) ?: fail(numberFormat)
```

**Example**

```kotlin
// /giveDiamond PLAYER_NAME AMOUNT
myPlugin.simpleCommand("giveDiamond") {
  val target: Player = player(0, notOnline = "ERROR: This player is not online now :S".color(ChatColor.RED))
  val amount: Int = int(1, numberFormat = "ERROR: The amount argument can be just numbers.".color(ChatColor.RED))

  target.inventory.addItem(item(Material.DIAMOND, amount = amount))
}
```
Documentation for `item(Material.DIAMOND, amount = amount)` can be found [here](https://github.com/DevSrSouza/KotlinBukkitAPI/wiki/Items#item-builder).

### Optional

All arguments are required to player add in the command, if the Player/Sender does not add the argument, the command will [fail](Command-Fail) sending the `argMissing` message to the Player/Sender.

Because of that, we have the `optional` extension for handle when we want an optional argument.

```kotlin
inline fun <T> Executor<*>.optional(block: () -> T): T?
```

Usage

This command will send the message `Welcome to my server!!` to the Sender or to a Player if he adds
```kotlin
myPlugin.simpleCommand("welcome") {
  val target: Player? = optional {
    player(index = 0, notOnline = "This player is not online".color(ChatColor.RED))
  }

  val message = "Welcome to my server!!"

  if(target != null) {
    target.msg(message)
  } else {
    sender.msg(message)
  }
}
```

----------

```kotlin
val PLAYER_MISSING_PARAMETER = "Missing player parameter!".color(ChatColor.RED)
val PLAYER_NOT_ONLINE = "The player specified is not online.".color(ChatColor.RED)

fun Executor<*>.player(
        index: Int,
        argMissing: BaseComponent = PLAYER_MISSING_PARAMETER,
        notOnline: BaseComponent = PLAYER_NOT_ONLINE
): Player = playerOrNull(index, argMissing) ?: fail(notOnline)
```

### Array

## Build your own

## TabComplete

## Arguments List

All arguments can be found on [command/arguments](https://github.com/DevSrSouza/KotlinBukkitAPI/tree/master/core/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/arguments) folder.