# VoxelCraft Launcher Android build

This repository builds the VoxelCraft Launcher debug APK with GitHub Actions.

## Add the Android source

Upload the supplied archive to the repository root with this exact filename:

`voxelcraft-launcher-source.zip`

The archive should contain the `voxelcraft-launcher/` project folder and its Gradle wrapper. Adding or updating that ZIP on `main` automatically starts the Android build.

## Get the APK

Open **Actions → Build Android APK**, select the latest successful run, and download the **VoxelCraftLauncher-debug-apk** artifact. The APK is named `app-debug.apk`.

You can also start a build manually from the workflow's **Run workflow** menu after the source ZIP has been added.

## Build configuration

- JDK 17
- Android SDK Platform 35
- Gradle 8.9 wrapper
- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`

The supplied source is a launcher foundation. It does not yet include the Android Java runtime and native graphics/windowing engine needed to run Minecraft Java Edition in-game.