InvUI Wiki - Work in Progress

Maven:
```xml
<repositories>
    <repository>
        <id>xenondevs</id>
        <url>https://repo.xenondevs.xyz/releases</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>de.studiocode.invui</groupId>
        <artifactId>InvUI</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```
Gradle:
```gradle
repositories {
    maven { url = uri("https://repo.xenondevs.xyz/releases") }
}

dependencies {
    implementation "de.studiocode.invui:InvUI:VERSION"
}
```