## Quick Links
- [Installation](https://github.com/LunaHD24/MoonBreak/wiki/Home#installation)
- [Integration](https://github.com/LunaHD24/MoonBreak/wiki/Home#integration)
- [Custom Blocks](https://github.com/LunaHD24/MoonBreak/wiki/Custom-Blocks)
- [Custom Tools](https://github.com/LunaHD24/MoonBreak/wiki/Custom-Tools)

## Installation
**Careful!** There are two version of releases:
- **no suffix** (compatible with `26.x`, min. Java 25+)
- **with the suffix** `-1.21.3` (compatible with `1.21.3-1.21.11`, min. Java 21+)

Download the *correct* version of the plugin under [Releases](https://github.com/LunaHD24/MoonBreak/releases) and put it into your `plugins` folder.
The plugin itself does not change anything until content is added through the API.

## Integration

### Gradle
Kotlin
```kotlin
repositories {
    maven("https://lunaa.dev/maven/repository")
}

dependencies {
    compileOnly("dev.lunaa.moonbreak:moonbreak-api:1.1.0")
}
```
Groovy
```groovy
repositories {
    maven {
        url = 'https://lunaa.dev/maven/repository'
    }
}

dependencies {
    compileOnly 'dev.lunaa.moonbreak:moonbreak-api:1.1.0'
}
```

### Maven
```xml
<repositories>
    <repository>
        <id>lunaa-dev-repo</id>
        <url>https://lunaa.dev/maven/repository/</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>dev.lunaa.moonbreak</groupId>
        <artifactId>moonbreak-api</artifactId>
        <version>1.1.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## Deinstallation
Blocks are stored in the chunks PersistentDataContainer. If you want to completely remove any data left behind by the MoonBreak API, you can do so by running the following command.
```
/moonbreak cleanup
```
You then need to manually confirm the cleanup by clicking on the chat message. Keep in mind that, to avoid massive amounts of chunk loads, unloaded chunks will not be loaded for cleanup. Any unloaded chunk still containing trailing data will be cleaned up upon being loaded, which is why, if you are unsure every chunk has been loaded to ensure cleanup, it is recommended to keep the plugin on your server for some time to make sure any trailing data has properly been cleaned up. This might be addressed in a future update to include an option for loading all chunks to avoid having the plugin installed for longer than actually needed.