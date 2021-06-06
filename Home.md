InvUI Wiki - Work in Progress

Maven:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.NichtStudioCode</groupId>
        <artifactId>InvUI</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```

Gradle:
```gradle
repositories {
    maven { url = uri("https://jitpack.io") }
}

dependencies {
    implementation group: "com.github.NichtStudioCode", name: "InvUI", version: "VERSION"
}