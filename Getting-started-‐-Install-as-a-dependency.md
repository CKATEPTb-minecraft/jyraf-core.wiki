### The first thing you need to do is to add Jyraf as a dependency to your plugin. You can find the latest version in the [README](https://github.com/CKATEPTb-minecraft/jyraf-core/blob/development/README.md).
```kotlin
repositories {
    maven("https://repo.jyraf.com/repository/maven-snapshots/")
}

dependencies {
    implementation("dev.ckateptb.minecraft:Jyraf-Core:<version>")
}
```
### Your next step will be to add Jyraf to your plugin.yml.
```yaml
name: ...
version: ...
main: ...
depend: [ "Jyraf-Core" ]
authors: ...
description: ...
```