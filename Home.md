## Quick Links
- [Gradle/Maven Integration](https://github.com/LunaHD24/MoonBreak/wiki/Home#gradlemaven-integration)
- [Custom Blocks](https://github.com/LunaHD24/MoonBreak/wiki/CustomBlocks)<br>
- [Custom Tools](https://github.com/LunaHD24/MoonBreak/wiki/CustomTools)<br>
- [Item Properties](https://github.com/LunaHD24/MoonBreak/wiki/CustomTools#itemproperties)

## Gradle/Maven Integration

### Gradle
Kotlin
```kotlin
repositories {
    maven("https://lunaa.dev/maven/repository")
}

dependencies {
    compileOnly("dev.lunaa.moonbreak:moonbreak-api:1.0.0")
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
    compileOnly 'dev.lunaa.moonbreak:moonbreak-api:1.0.0'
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
        <version>1.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```