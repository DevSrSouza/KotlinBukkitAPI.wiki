## What is Arguments

Arguments is an extension function for [Executor](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/core/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt#L64) that add some parser to the arguments passed by the Player/Sender in the command.

Important you read first [Command Fail](Command-Fail) because the Arguments Extensions works with them.

```kotlin
val PLAYER_MISSING_PARAMETER = "Missing player parameter!".color(ChatColor.RED)

// return null if player is not online
fun Executor<*>.playerOrNull(
        index: Int,
        argMissing: BaseComponent = PLAYER_MISSING_PARAMETER
): Player? = string(index, argMissing).let { Bukkit.getPlayerExact(it) }
```

- `index` is argument position that the player should inform (start in zero, like `args` array)
- `argMissing` is the message to send the Player/Sender if the argument was not informed.

## Usage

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

```kotlin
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