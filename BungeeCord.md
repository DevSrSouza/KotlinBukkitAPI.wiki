KotlinBukkitAPI provides an easy way to send and receive responses from BungeeCord Messages with the power of Coroutines and suspend functions.

Provided functions by the KotlinBukkitAPI:

```kotlin
// sends the player to a Server
fun server(server: String)
// returns the IP of the Player (Address and Port)
suspend fun ip(): Pair<String, Int>
// returns the amout of players online in a server or "ALL" to all servers
suspend fun online(server: String = "ALL"): Int
// returns the current server name in the BungeeCord
suspend fun getServerName(): String
// Kicks a Player from the Proxy (BungeeCord)
fun kickPlayer(player: String, reason: String)
```

#### Usage

```kotlin
player.bungeecord.server("factions")

val playerIp = player.bungeecord.ip()

player.msg("Your current ip is: $playerIp")
```
