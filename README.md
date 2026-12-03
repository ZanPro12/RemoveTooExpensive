# Remove Too Expensive

Anvils never show "Too Expensive!". Anvil costs cap at **50 levels**, so repairs and enchanting always stay possible.

Fabric mod for **Minecraft Java 26.4** (this branch is built against **26.4-pre-3**), version **1.2.0+26.4-pre3**. The 26.3 version (1.1.0) is on the `main` branch. Does not need Fabric API. Install on both the client and the server.

- Renaming and combining cost at most 50 levels instead of hitting the vanilla limit of 40.
- When the left slot holds a **stack** of items, the vanilla rules apply unchanged.

> This feature is also part of [ZanPro's Enhanced Core](https://github.com/ZanPro12/ZanProsEnhancedCore). Don't install both.

## About this source

The original source files were lost. This source was recovered by decompiling the released `RemoveTooExpensive.jar` (1.1.0). It was checked by building it again: the new jar's bytecode and resources are identical to the original. Code comments couldn't be recovered.

## Building

Needs **JDK 25**. The Gradle wrapper is included.

```powershell
.\gradlew.bat clean build
```

The jar ends up in `build/libs/`. GitHub Actions builds every push and uploads the jar as an artifact (Actions tab → latest run → Artifacts).

If Gradle picks the wrong JDK on Windows, put this line in `%USERPROFILE%\.gradle\gradle.properties` (not in the project):

```
org.gradle.java.home=C:/Program Files/Java/jdk-25.0.3
```
## License

MIT
