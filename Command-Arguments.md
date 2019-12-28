## What is Arguments

Arguments is an extension function for [Executor](https://github.com/DevSrSouza/KotlinBukkitAPI/blob/master/core/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/CommandDSL.kt#L64) that add some parser to the arguments passed by the Player/Sender in the command.

Important you read first [Command Fail](Command-Fail) because the Arguments Extensions is based on then.

```kotlin
val PLAYER_MISSING_PARAMETER = "Missing player parameter!".color(ChatColor.RED)

// return null if player is not online
fun Executor<*>.playerOrNull(
        index: Int,
        argMissing: BaseComponent = PLAYER_MISSING_PARAMETER
): Player? = string(index, argMissing).let { Bukkit.getPlayerExact(it) }
```

## Usage

### Optional

All arguments are required to player add in the command, if the Player/Sender does not add the argument, the command will [fail](Command-Fail) sending the `argMissing` message to the Player/Sender.

### Array

## Build your own

## TabComplete

## Arguments List

All arguments can be found on [command/arguments](https://github.com/DevSrSouza/KotlinBukkitAPI/tree/master/core/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command/arguments) folder.