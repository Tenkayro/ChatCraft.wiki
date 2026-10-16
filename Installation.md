# Installation

## Requirements

- Minecraft 1.21.1
- Fabric Loader
- Fabric API
- Mod Menu
- Java 21

## Install a release

1. Download the ChatCraft JAR from the repository's Releases page.
2. Copy it into the `mods` directory of your Minecraft or Prism Launcher instance.
3. Install Fabric API and Mod Menu in the same instance.
4. Start Minecraft with the Fabric profile.

## Build from source

Clone the repository and run this command in PowerShell from the project directory:

```powershell
.\gradlew.bat clean build
```

The finished JAR is written to `build/libs/`. The project-local Gradle settings select Java 21, so no Java environment variable needs to be supplied with every build command.

In VS Code, `Ctrl+Shift+B` can be used to run the configured build task.

