You need to add the following in the `repositories` block:

Groovy:
```groovy
maven {
    url = "https://ytg1234.github.io/maven"
}
```
Kotlin:
```kotlin
maven(url = "https://ytg1234.github.io/maven") {}
```

and add the following in the `dependencies` block:

Groovy:
```groovy
include(modImplementation("io.github.ytg1234:fabric-recipe-conditions:<version>"))
```
Kotlin:
```kotlin
include(modImplementation("io.github.ytg1234", "fabric-recipe-conditions", "<version>"))
```

The current latest version is `0.3.0`
