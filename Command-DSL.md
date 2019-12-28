In this section we will learn how to make commands much IZI using KotlinBukkitAPI. You can see all the code [here](https://github.com/DevSrSouza/KotlinBukkitAPI/tree/master/core/src/main/kotlin/br/com/devsrsouza/kotlinbukkitapi/dsl/command)

## Simple Command DSL

```kotlin
fun Plugin.simpleCommand(
        name: String,
        vararg aliases: String = arrayOf(),
        description: String = "",
        block: ExecutorBlock
)
```

Simple, but, what is ExecutorBlock? is simples too, is a lambda with a Receiver.

```kotlin
typealias ExecutorBlock = Executor<CommandSender>.() -> Unit

class Executor<E : CommandSender>(
        val sender: E,
        val label: String,
        val args: Array<out String>,
        val command: CommandDSL
)
```

Usage

```kotlin
myPlugin.simpleCommand("hello") {
  sender.msg("world")
}
```

To be clear, to command are auto registered.

----------

#### [Command Fail](Command-Fail)

```kotlin
myPlugin.simpleCommand("warp") {
  val player = sender as? Player ?: fail("Please, use this command just in game")
  val arg0 = args.getOrNull(0) ?: fail("Please add the warp name")
  val warp = warpManager.findWarp(arg0) ?: fail("This warp was not found")

  warp.teleport(player)
}
```

--------

#### [Command Arguments](Command-Arguments)
```kotlin
myPlugin.simpleCommand("tp") {
  val player = sender as? Player ?: fail("Please, use this command just in game")

  val target = player(
      0,
      "Is missing the Player argument".color(ChatColor.RED),
      "This player is not online".color(ChatColor.RED)
  )

  player.teleport(target)
}
```

## Command DSL

**Simple Commmand DSL vs Command DSL**: Command DSL has sub commands, support for permission, permission message, tab complete and much more.
