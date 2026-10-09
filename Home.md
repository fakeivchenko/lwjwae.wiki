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

## Guides

Each guide shows one feature beyond the tutorial, with a small application that you can run.

- [Pass objects through the bridge](Pass-objects-through-the-bridge): records and other objects
  in bindings and events, through a codec.
- [Stream bytes between the page and Java](Stream-bytes-between-the-page-and-Java): calls that
  carry bytes, answers that stream, and cancelling them.
- [Open several windows](Open-several-windows): windows from Java and from pages, messages
  between them, and child and modal windows.
- [Place and control a window](Place-and-control-a-window): size, place, full screen, on top, the
  screens, and a window that remembers where it was.
- [Make a transparent window](Make-a-transparent-window): a widget of any shape over the desktop.
- [Add menus](Add-menus): a menu bar, a context menu, and menus that the page opens.
- [Register global shortcuts](Register-global-shortcuts): keys that reach the application from any
  other one.
- [Show progress in the taskbar](Show-progress-in-the-taskbar): a bar and a count on the icon of
  the application.
- [Use the clipboard](Use-the-clipboard): text and images, from Java and from the page.
- [Handle dropped files](Handle-dropped-files): the paths of files that land on a window.
- [Zoom the page](Zoom-the-page): from Java, with one call.
- [Set the window icon](Set-the-window-icon): from the parameters, and from Java at any time.
- [Follow the theme of the desktop](Follow-the-theme-of-the-desktop): light and dark, in Java and on
  the page.
- [Use cookies](Use-cookies): sign a user in from Java, and read what the page sees.
- [Store data in SQLite](Store-data-in-SQLite): a database in one file, from Java and from the page.
- [Keep secrets](Keep-secrets): tokens and passwords in the credential store of the system.
- [Show dialogs](Show-dialogs): files and folders to open, and questions.
- [Run a single instance](Run-a-single-instance): a second start that hands its files to the
  first.
- [Open your own links and files](Open-your-own-links-and-files): a scheme such as `notes://` and
  the types of files that the application opens.
- [Update the application](Update-the-application): signed releases that the application finds,
  downloads, and installs.
- [Handle page permissions](Handle-page-permissions): the camera and the microphone, denied until
  Java says yes.
- [Handle links and page loads](Handle-links-and-page-loads): where links go, what Java sees of the
  page, and a development server with hot reload.

## Reference

- [Gradle plugin](Gradle-plugin): what the plugin does, the short form of a build script, the page
  built with npm, the packages, signing, and the tasks.
- [Gradle plugin configuration](Gradle-plugin-configuration): every setting of the `lwjwae {}`
  block, with its default.
- [README](https://github.com/fakeivchenko/lwjwae#readme): the whole API, the modules, and the
  requirements of each platform.
- [Releases](https://github.com/fakeivchenko/lwjwae/releases): the versions and what changed in
  each.
- [lwjwae-codecs](https://github.com/fakeivchenko/lwjwae-codecs): the JSON codecs for typed
  bindings and events.
