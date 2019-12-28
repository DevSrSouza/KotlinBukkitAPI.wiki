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
