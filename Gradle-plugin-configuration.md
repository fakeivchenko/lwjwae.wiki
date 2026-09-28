Every setting of the `lwjwae {}` block is optional. The example below lists all of them, each with
its default in the comment. For what the plugin does and the short forms, see the
[Gradle plugin](Gradle-plugin).

```kotlin
lwjwae {
    managed = true                        // false: add nothing, declare the dependencies and the processor yourself
    version = "0.7.1"                     // lwjwae-core and the backends; default: the plugin's
    codecsVersion = "0.1.3"               // the codec modules; default: the plugin's
    backends = Backends.CURRENT_PLATFORM  // or ALL, NONE
    linuxBackend = LinuxBackend.GTK3      // or GTK4: GTK 4 and WebKitGTK 6.0
    codec = Codec.NONE                    // or JACKSON, GSON, JSONB; shortcuts: jackson(), gson(), jsonb()
    jsonbProvider = "org.eclipse:yasson"  // the implementation that comes with JSONB, group:artifact
    jsonbProviderVersion = "3.0.4"        // and its version; both at once: jsonb("group:artifact:version")

    imageName = "my-app"                  // the executable; default: the project name
    displayName = "My app"                // what people see; default: imageName
    vendor = "Example <hello@example.com>"   // the company, the manufacturer, the Debian maintainer
    icon = file("app.png")                // one square PNG, 256 px or larger; default: src/main/icons/app.png, if there
    embedResources = true                 // the files of src/main/resources go into the image
    optimizeForSize = true                // -Os
    maxHeapSize = "64m"                   // -R:MaxHeapSize; "" leaves it unset
    toolchainDetection = false            // true: find a GraalVM through Gradle toolchains instead of GRAALVM_HOME
    buildArgs.add("--verbose")            // appended to the native-image command line

    windows {
        icon = file("custom.ico")         // a ready-made .ico instead of the one rendered from icon
        iconSizes = listOf(16, 24, 32, 48, 64, 128, 256)
        console = false                   // true: keep a console window
        fileDescription = "My app"        // default: displayName
        productName = "My product"        // default: displayName
        companyName = "Example and Co"    // default: vendor, without its address
        copyright = "(c) Example"
        version = "1.2.3"                 // default: the project version
        resourceScript = file("custom.rc")   // replaces the generated script
    }

    macos {
        bundleIdentifier = "com.example.myapp"   // default: GROUP.NAME, other characters as -
        bundleName = "My app"             // default: displayName; also names the .app
        version = "1.2.3"                 // default: the project version
        infoPlist = file("Info.plist")    // replaces the generated property list
        signingIdentity = "Developer ID Application: Example (TEAMID)"   // codesign the bundle; unset: unsigned
    }

    packaging {
        all()                             // every format on; one by one: deb(), appImage(), dmg(), msi()
        description = "One line about the app"   // default: the project description, or displayName
        homepage = "https://example.com"
        categories = listOf("Utility")    // the Linux menu categories

        deb {                             // a block turns the format on; enabled = false turns it off
            packageName = "my-app"        // default: imageName, lowercased
            maintainer = "Example <hello@example.com>"   // required by the format; default: vendor, if it has an address
            depends = listOf("libgtk-3-0t64 | libgtk-3-0", "libwebkit2gtk-4.1-0")   // default: the packages of linuxBackend
            section = "utils"
            priority = "optional"
            version = "1.2.3"             // default: the project version
        }
        appImage {
            fileName = "my-app"           // default: imageName
            tool = file("appimagetool-x86_64.AppImage")   // instead of the downloaded one
        }
        dmg {
            volumeName = "My app"         // default: macos.bundleName
        }
        msi {
            perUser = true                // false: Program Files, asks for elevation
            upgradeCode = "GUID"          // keep stable; default: derived from group and name
            manufacturer = "Example"      // default: vendor, without its address, or displayName
            productName = "My app"        // default: displayName
            wixVersion = "6.0.2"          // installed when no wix is on the PATH
            tool = file("wix.exe")        // instead of the PATH or the cache
            fileName = "my-app"           // default: imageName
        }
    }
}
```

`Backends`, `LinuxBackend`, and `Codec` are in the `dev.ivchenko.lwjwae.gradle` package. Import them
at the top of `build.gradle.kts`, or write the full name, such as
`dev.ivchenko.lwjwae.gradle.Backends.ALL`. The codec has short forms that need neither:
`jackson()`, `gson()`, and `jsonb()`.

`graalvmNative {}` of the Native Build Tools plugin stays available for anything that isn't listed.

## Dependencies

`Backends.CURRENT_PLATFORM` selects `lwjwae-windows`, `lwjwae-macos`, or the backend of
`linuxBackend` by the operating system that runs the build, which is the right backend for a native
image built on that machine. On Linux, that is `lwjwae-gtk` by default, or `lwjwae-gtk4` for
distributions that ship WebKitGTK 6.0 without 4.1; the `Depends` of the `.deb` follow the choice.
`Backends.ALL` puts all four backends on the classpath, for a JAR file that runs anywhere.

## Names

`displayName` and `vendor` fill in the names of every platform, which you can still set one by one:

| Setting | Default |
|---|---|
| `windows.fileDescription`, `windows.productName` | `displayName` |
| `windows.companyName` | `vendor`, without the address |
| `macos.bundleName`, which also names the `.app` | `displayName` |
| `packaging.deb.maintainer` | `vendor`, when it has an address in `<>`; the `.deb` needs one |
| `packaging.msi.manufacturer` | `vendor`, without the address, or else `displayName` |
| `packaging.msi.productName` | `displayName` |
| `packaging.description` | The project `description`, or else `displayName` |

## Packages

A format is off until the build script names it: with `packaging.all()`, with its short form such
as `deb()`, or with its block, such as `deb { section = "editors" }`. `enabled = false` in a block
turns the format off again.

Every setting is wired lazily, through providers, so the `lwjwae {}` block can come anywhere after
the `plugins {}` block.
