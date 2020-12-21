You need to add the following in the `repositories` block:
```groovy
maven {
    url = "https://ytg1234.github.io/maven"
}
```

and add the following in the `dependencies` block:
```groovy
include(modImplementation("io.github.ytg1234:recipeconditions:<version>"))
```
The current latest version is `0.2.0`
