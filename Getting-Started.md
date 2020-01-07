## Setup

### Gradle Groovy
```groovy
repositories {
  maven {
    name = "KotlinBukkitAPI"
    url = "http://nexus.devsrsouza.com.br/repository/maven-public/"
  }
}

dependencies {
  compileOnly "br.com.devsrsouza.kotlinbukkitapi:core:0.1.0-SNAPSHOT" // core
}
```

### Gradle Kotlin DSL
```kotlin
repositories {
  maven {
    name = "KotlinBukkitAPI"
    url = uri("http://nexus.devsrsouza.com.br/repository/maven-public/")
  }
}

dependencies {
  compileOnly("br.com.devsrsouza.kotlinbukkitapi:core:0.1.0-SNAPSHOT") // core
}
```