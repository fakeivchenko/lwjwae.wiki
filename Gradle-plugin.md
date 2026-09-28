The lwjwae Gradle plugin, `dev.ivchenko.lwjwae`, sets a Java project up as an lwjwae application.
One line in `plugins {}` replaces the dependencies, the JVM flags, the native image configuration,
and the packaging scripts that an application would otherwise keep by hand.

## What it does

- **Dependencies.** `lwjwae-core` to compile against, the backend of the machine that runs the
  build at runtime, a codec from [lwjwae-codecs](https://github.com/fakeivchenko/lwjwae-codecs) when
  you ask for one, and the `lwjwae-processor` annotation processor for `@BridgeType`. The versions
  come with the plugin, so there is nothing to keep in sync.
- **The JVM.** `gradle run` gets `--enable-native-access=ALL-UNNAMED`, even when the build script
  sets its own `applicationDefaultJvmArgs`.
- **The native image.** The plugin applies the GraalVM Native Build Tools plugin and configures
  `nativeCompile`: native access, `-Os`, a capped heap, the resources of the project, and the name
  of the executable.
- **Windows.** A GUI executable that opens no console, with the icon and a version block for the
  properties dialog, compiled by `rc.exe`.
- **macOS.** An `Info.plist` in the executable, with the bundle identifier that the processes of
  WebKit need.
- **Packages.** A `.deb` and an AppImage on Linux, an `.app` bundle and a `.dmg` on macOS, and an
  `.msi` installer on Windows.

## Apply the plugin

The plugin and the library are published to `https://repo.ivchenko.dev/releases`. In
`settings.gradle.kts`:

```kotlin
pluginManagement {
    repositories {
        maven("https://repo.ivchenko.dev/releases")
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven("https://repo.ivchenko.dev/releases")
    }
}
```

In `build.gradle.kts`:

```kotlin
plugins {
    application
    id("dev.ivchenko.lwjwae").version("0.1.1")
}

application {
    mainClass = "com.example.Main"
}
```

That is a whole build script: `./gradlew run` starts the application, and
`./gradlew nativeCompile` builds the executable.

## The short form

Most applications need a name, a codec, and packages. Each has a one-line form in the `lwjwae {}`
block:

```kotlin
lwjwae {
    displayName = "My app"
    vendor = "Example <hello@example.com>"
    jackson()
    packaging.all()
}
```

| Line | What it does |
|---|---|
| `displayName = "My app"` | The name that the menus, the taskbar, the Dock, and the installers show. |
| `vendor = "Example <hello@example.com>"` | The company on Windows, and the maintainer of the Debian package. |
| `jackson()` | Adds the Jackson codec. `gson()`, `jsonb()`, and `jsonb("group:artifact:version")` pick another one. |
| `packaging.all()` | Turns on every package format. `deb()`, `appImage()`, `dmg()`, and `msi()` turn on one. |

The icon needs no line: the plugin takes `src/main/icons/app.png` when the project has it. Every
short form sets a property that you can also set on its own, next to every other setting in the
[Gradle plugin configuration](Gradle-plugin-configuration).

## Types that cross the bridge

`bind(name, Class, handler)`, `emit(name, Object)`, and typed events need a codec, and the types
that they carry need reflection metadata in a native image. Mark the outermost ones with
`@BridgeType`:

```java
@BridgeType
public record Outline(String name, List<Point> points) {}
```

The `lwjwae-processor` annotation processor, which the plugin adds, writes the metadata for them
and for every type that they hold. The plugin adds it from lwjwae 0.8.0, the first release that has
it. With an older `version`, write the metadata yourself in
`src/main/resources/META-INF/native-image/GROUP/NAME/reachability-metadata.json`.

## Package the application

```sh
./gradlew packageAll
```

`packageAll` builds the formats that are turned on and that the current operating system can make,
and puts them in `build/lwjwae/dist`:

| On | You get | Needs |
|---|---|---|
| Linux | `my-app_1.0.0_amd64.deb`: the executable in `/usr/bin`, a menu entry, the icon; depends on the GTK and WebKitGTK packages | Nothing |
| Linux | `my-app-1.0.0-x86_64.AppImage`: one file that runs on any Linux with WebKitGTK | `appimagetool` and the AppImage runtime, pinned releases that the plugin downloads once into the Gradle cache and checks by SHA-256 |
| macOS | `My app.app` and `My app-1.0.0.dmg` | `hdiutil`, part of macOS; `codesign` when `macos.signingIdentity` is set |
| Windows | `my-app-1.0.0.msi`: installs for the current user without administrator rights, with a Start menu shortcut and an uninstaller | The WiX Toolset, which the plugin installs once into the Gradle cache with `dotnet tool install`, so the .NET SDK |

The plugin writes the `.deb` itself, so it needs no `dpkg`. The AppImage carries the executable, the
menu entry, and the icon, but not WebKitGTK: the file stays small, and pages render with the WebKit
of the system, which gets its security updates from the distribution. The MSI replaces an older
installation of the same application; its upgrade code comes from the group and the name of the
project, and must stay the same for the life of the application.

On Linux, the icon is installed under the name `GROUP.NAME`, such as `com.example.my-app`, so that
an icon theme with a generic icon of the same name as the executable can't replace it.

## Ship one JAR file for every platform

A native image is built for one platform, but a JAR file can carry every backend:

```kotlin
lwjwae {
    backends = dev.ivchenko.lwjwae.gradle.Backends.ALL
}
```

Each backend checks the operating system and its libraries before it loads anything, so the ones
that don't apply step aside. Where both WebKitGTK versions are installed, the GTK 3 backend wins.

## Tasks

| Task | Runs on | Output |
|---|---|---|
| `generateWindowsIcon` | Any platform, when there is an icon | `build/lwjwae/windows/app.ico` |
| `generateWindowsResourceScript` | Any platform | `build/lwjwae/windows/app.rc` |
| `compileWindowsResources` | Windows, before `nativeCompile` | `build/lwjwae/windows/app.res` |
| `generateInfoPlist` | Any platform; before `nativeCompile` on macOS | `build/lwjwae/macos/Info.plist` |
| `packageDeb` | Linux | `build/lwjwae/dist/*.deb` |
| `packageAppImage` | Linux | `build/lwjwae/dist/*.AppImage` |
| `packageApp` | Any platform; signs on macOS only | `build/lwjwae/dist/*.app` |
| `packageDmg` | macOS | `build/lwjwae/dist/*.dmg` |
| `packageMsi` | Windows | `build/lwjwae/dist/*.msi` |
| `packageAll` | The formats that are turned on, on the current platform | All of the above that apply |

Each `package*` task runs when you call it, whether its format is turned on or not.

## Use lwjwae without the plugin

To declare the modules yourself, add the library, a backend for each platform that you want to run
on, and the JVM flag:

```kotlin
plugins {
    application
}

repositories {
    mavenCentral()
    maven("https://repo.ivchenko.dev/releases")
}

dependencies {
    implementation("dev.ivchenko.lwjwae:lwjwae-core:0.7.1")
    runtimeOnly("dev.ivchenko.lwjwae:lwjwae-gtk:0.7.1")
    runtimeOnly("dev.ivchenko.lwjwae:lwjwae-windows:0.7.1")
    runtimeOnly("dev.ivchenko.lwjwae:lwjwae-macos:0.7.1")
}

application {
    mainClass = "com.example.Main"
    applicationDefaultJvmArgs = listOf("--enable-native-access=ALL-UNNAMED")
}
```

For a native image, apply `org.graalvm.buildtools.native` and add
`--enable-native-access=ALL-UNNAMED` to its `buildArgs`. List the pages of the application in
`src/main/resources/META-INF/native-image/GROUP/NAME/reachability-metadata.json`, such as
`{"resources": [{"glob": "app/**"}]}`; the lwjwae modules ship the metadata of their own native
calls.
