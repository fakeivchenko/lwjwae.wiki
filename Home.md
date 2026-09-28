lwjwae is a Java library that shows a web page in a native window. You write the interface in HTML,
CSS, and JavaScript, and the logic in Java. The window uses the web engine that the operating system
already has, so the application stays small and starts fast.

In this tutorial, you build a small notes application step by step. By the end, the application
saves notes in Java, shows them on the page, draws its own title bar, exports notes through a native
file dialog, keeps running in the system tray, and shows a notification when an export is done.
Then you give it an icon and a name, build it as a native executable, and package it for Linux,
Windows, and macOS with the lwjwae Gradle plugin.

![The finished notes application on KDE Plasma and on Windows 11](images/step-4.png)

## Tutorial

Each page adds one feature to the notes application and ends with a link to the next one.

1. [Set up the project](1.-Set-up-the-project)
2. [Open a window](2.-Open-a-window)
3. [Call Java from the page](3.-Call-Java-from-the-page)
4. [Send events from Java to the page](4.-Send-events-from-Java-to-the-page)
5. [Draw your own title bar](5.-Draw-your-own-title-bar)
6. [Export notes through a native dialog](6.-Export-notes-through-a-native-dialog)
7. [Keep the application in the tray](7.-Keep-the-application-in-the-tray)
8. [Show notifications](8.-Show-notifications)
9. [Give the application an icon and a name](9.-Give-the-application-an-icon-and-a-name)
10. [Build a native executable](10.-Build-a-native-executable)
11. [Package the application](11.-Package-the-application)

## Reference

- [Gradle plugin](Gradle-plugin): what the plugin does, the short form of a build script, the
  packages, and the tasks.
- [Gradle plugin configuration](Gradle-plugin-configuration): every setting of the `lwjwae {}`
  block, with its default.
- [README](https://github.com/fakeivchenko/lwjwae#readme): the whole API, the modules, and the
  requirements of each platform.
- [Releases](https://github.com/fakeivchenko/lwjwae/releases): the versions and what changed in
  each.
- [lwjwae-codecs](https://github.com/fakeivchenko/lwjwae-codecs): the JSON codecs for typed
  bindings and events.
