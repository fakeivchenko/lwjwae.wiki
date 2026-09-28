# Build your first desktop application with lwjwae

lwjwae is a Java library that shows a web page in a native window. You write the interface in HTML,
CSS, and JavaScript, and the logic in Java. The window uses the web engine that the operating system
already has, so the application stays small and starts fast.

In this tutorial, you build a small notes application step by step. By the end, the application
saves notes in Java, shows them on the page, draws its own title bar, exports notes through a native
file dialog, and keeps running in the system tray.

![The finished notes application on KDE Plasma and on Windows 11](images/step-4.png)

## Contents

1. [Before you begin](#before-you-begin)
1. [Set up the project](#set-up-the-project)
1. [Step 1: Open a window](#step-1-open-a-window)
1. [Step 2: Call Java from the page](#step-2-call-java-from-the-page)
1. [Step 3: Send events from Java to the page](#step-3-send-events-from-java-to-the-page)
1. [Step 4: Draw your own title bar](#step-4-draw-your-own-title-bar)
1. [Step 5: Export notes through a native dialog](#step-5-export-notes-through-a-native-dialog)
1. [Step 6: Keep the application in the tray](#step-6-keep-the-application-in-the-tray)
1. [Package the application](#package-the-application)
1. [What's next](#whats-next)

## Before you begin

Make sure that you have the following:

- **Java 25** or later.
- **Gradle 9** or later. The examples use the Kotlin DSL.
- **A web engine** for your platform:

  | Platform | What you need |
  |---|---|
  | Linux | GTK 3 and WebKitGTK 4.1. On Ubuntu and Debian, install `libgtk-3-0t64` and `libwebkit2gtk-4.1-0`. |
  | Windows | Windows 10 or 11 with the WebView2 runtime. Windows 11 includes it, and Microsoft Edge installs it on Windows 10. |
  | macOS | Nothing else. AppKit and WebKit are part of the system. |

## Set up the project

1. Create a directory for the project with the following layout:

   ```text
   notes/
   ├── settings.gradle.kts
   ├── build.gradle.kts
   └── src/main/
       ├── java/com/example/notes/Main.java
       └── resources/app/
           ├── index.html
           └── style.css
   ```

1. In `settings.gradle.kts`, name the project:

   ```kotlin
   rootProject.name = "notes"
   ```

1. In `build.gradle.kts`, add the lwjwae repository, the API module, and a backend module for each
   platform that you want to run on:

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

   java {
       toolchain {
           languageVersion = JavaLanguageVersion.of(25)
       }
   }

   application {
       mainClass = "com.example.notes.Main"
       applicationDefaultJvmArgs = listOf("--enable-native-access=ALL-UNNAMED")
   }
   ```

   `lwjwae-core` is the API that your code uses. The backend modules are needed only at runtime.
   Each one checks the operating system before it loads anything, so the same JAR file runs on
   Linux, Windows, and macOS.

   lwjwae calls native code through the Foreign Function and Memory API. The
   `--enable-native-access=ALL-UNNAMED` flag lets it do that without a warning.

## Step 1: Open a window

1. In `src/main/resources/app/index.html`, write the page:

   ```html
   <!doctype html>
   <html lang="en">
     <head>
       <meta charset="utf-8">
       <title>Notes</title>
       <link rel="stylesheet" href="style.css">
     </head>
     <body>
       <main>
         <h1>Notes</h1>
         <textarea id="note" placeholder="Write a note"></textarea>
         <button id="save">Save</button>
         <p id="status"></p>
       </main>
     </body>
   </html>
   ```

1. In `src/main/resources/app/style.css`, add the styles:

   ```css
   body {
     margin: 0;
     background: #f8fafc;
     color: #0f172a;
     font-family: system-ui, sans-serif;
   }

   main {
     display: grid;
     gap: 0.75rem;
     max-width: 36rem;
     margin: 0 auto;
     padding: 2rem 1.5rem;
   }

   h1 {
     margin: 0;
     font-size: 1.75rem;
   }

   textarea {
     min-height: 6rem;
     padding: 0.75rem;
     border: 1px solid #cbd5e1;
     border-radius: 8px;
     font: inherit;
     resize: vertical;
   }

   main button {
     justify-self: start;
     padding: 0.5rem 1.25rem;
     border: 0;
     border-radius: 8px;
     background: #2563eb;
     color: white;
     font: inherit;
     cursor: pointer;
   }

   #status {
     margin: 0;
     color: #15803d;
   }

   ul {
     margin: 0;
     padding-left: 1.25rem;
   }
   ```

1. In `src/main/java/com/example/notes/Main.java`, open a window on the page:

   ```java
   package com.example.notes;

   import dev.ivchenko.lwjwae.Application;

   public class Main {
     public static void main(String[] args) {
       Application.launch("Notes", "app/index.html");
     }
   }
   ```

   `Application.launch` picks the backend for the current platform, opens a window titled
   `Notes`, and loads `app/index.html` from the resources of the application. The call returns
   when the user closes the window.

1. Run the application:

   ```sh
   ./gradlew run
   ```

   A window opens with the page:

   ![The notes page in a window on KDE Plasma and on Windows 11](images/step-1.png)

The page loads from the classpath under its own address, `app://local/app/index.html`, or
`http://app.localhost/app/index.html` on Windows. Relative links, stylesheets, and `fetch` calls
work the way that they do on a web server.

## Step 2: Call Java from the page

A binding makes a Java function callable from JavaScript. In this step, the **Save** button hands
the note to Java, which stores it and answers with a status message.

1. In `Main.java`, bind a function named `saveNote`:

   ```java
   package com.example.notes;

   import dev.ivchenko.lwjwae.Application;
   import dev.ivchenko.lwjwae.Window;
   import dev.ivchenko.lwjwae.WindowParameters;
   import java.util.List;
   import java.util.concurrent.CopyOnWriteArrayList;

   public class Main {
     private static final List<String> NOTES = new CopyOnWriteArrayList<>();

     public static void main(String[] args) {
       Application.launch(WindowParameters.of("Notes", "app/index.html"), Main::setUp);
     }

     static void setUp(Window window) {
       window.bind(
           "saveNote",
           note -> {
             NOTES.add(note);
             return "Saved " + NOTES.size() + (NOTES.size() == 1 ? " note" : " notes");
           });
     }
   }
   ```

   `setUp` runs before the page loads, so the page finds `saveNote` from its first line of
   script. The handler runs on a virtual thread of its own, so it can block, read files, or call
   a server without freezing the window.

1. In `src/main/resources/app/app.js`, call the function when the user clicks **Save**:

   ```js
   const note = document.querySelector("#note");
   const status = document.querySelector("#status");

   document.querySelector("#save").addEventListener("click", async () => {
     status.textContent = await window.saveNote(note.value);
     note.value = "";
   });
   ```

   Every binding is an `async` function on the page: it returns a promise that resolves to what
   the Java handler returns.

1. In `index.html`, load the script at the end of `body`:

   ```html
       <script src="app.js"></script>
     </body>
   ```

1. Run the application, write a note, and click **Save**:

   ![The page shows "Saved 1 note" after the click](images/step-2.png)

## Step 3: Send events from Java to the page

Java can also start the conversation. An event carries a name and a payload from Java to every
listener on the page. In this step, Java announces each new note, and the page adds it to a list.

1. In `Main.java`, emit an event after the note is stored:

   ```java
   static void setUp(Window window) {
     window.bind(
         "saveNote",
         note -> {
           NOTES.add(note);
           window.emit("noteAdded", note);
           return "Saved " + NOTES.size() + (NOTES.size() == 1 ? " note" : " notes");
         });
   }
   ```

1. In `index.html`, add a list after the status line:

   ```html
         <p id="status"></p>
         <ul id="notes"></ul>
   ```

1. In `app.js`, listen for the event:

   ```js
   lwjwae.listen("noteAdded", (event) => {
     const item = document.createElement("li");
     item.textContent = event.payload;
     document.querySelector("#notes").append(item);
   });
   ```

   `window.lwjwae` is the page side of the library. Besides `listen`, it has `emit` to send
   events to Java, `window` to control the window, `dialog` for native dialogs, and `clipboard`.

1. Run the application and save a few notes:

   ![Each saved note appears in the list](images/step-3.png)

## Step 4: Draw your own title bar

`WindowParameters` describes the window: its size, its limits, its title bar, and more. In this
step, the window gets a fixed starting size and a title bar that the page draws.

1. In `Main.java`, build the parameters of the window:

   ```java
   public static void main(String[] args) {
     Application.launch(
         WindowParameters.builder()
             .title("Notes")
             .size(720, 520)
             .minimumSize(480, 360)
             .decorated(false)
             .resource("app/index.html")
             .build(),
         Main::setUp);
   }
   ```

   `decorated(false)` removes the title bar of the system. The window keeps its shadow, its
   resize edges, and its rounded corners where the platform has them.

1. In `index.html`, add a header at the start of `body`:

   ```html
     <body>
       <header data-lwjwae-drag>
         <span>Notes</span>
         <button onclick="lwjwae.window.minimize()">&#x2013;</button>
         <button onclick="lwjwae.window.toggleMaximize()">&#x25a1;</button>
         <button id="close" onclick="lwjwae.window.close()">&#x2715;</button>
       </header>
   ```

   The `data-lwjwae-drag` attribute marks where the user can grab the window. A drag there moves
   the window, and a double click maximizes it, the way that a title bar does. The buttons keep
   their clicks.

1. In `style.css`, style the header:

   ```css
   header {
     display: flex;
     align-items: center;
     height: 40px;
     padding-left: 1rem;
     background: #1e293b;
     color: white;
   }

   header span {
     flex: 1;
   }

   header button {
     width: 46px;
     height: 40px;
     border: 0;
     background: transparent;
     color: white;
     font-size: 1rem;
   }

   header button:hover {
     background: #334155;
   }

   header #close:hover {
     background: #dc2626;
   }
   ```

1. Run the application. The page now draws the whole window:

   ![The window with the title bar of the page](images/step-4.png)

## Step 5: Export notes through a native dialog

Dialogs of the platform are available from Java and from the page. In this step, an **Export**
button asks where to save the notes and writes them to a text file.

1. In `Main.java`, add the following imports:

   ```java
   import java.io.IOException;
   import java.nio.file.Files;
   import java.nio.file.Path;
   import java.util.Optional;
   ```

1. At the end of `setUp`, bind a function named `exportNotes`:

   ```java
   window.bind(
       "exportNotes",
       _ -> {
         Optional<Path> file = window.pickSaveFile("notes.txt").join();
         if (file.isEmpty()) {
           return "Export canceled";
         }
         try {
           Files.write(file.get(), NOTES);
         } catch (IOException e) {
           return "Export failed: " + e.getMessage();
         }
         return "Exported to " + file.get();
       });
   ```

   `pickSaveFile` shows the save dialog of the platform over the window and returns a future. The
   handler runs on its own virtual thread, so `join` waits for the user without blocking the
   window. The future holds an empty `Optional` if the user cancels.

1. In `index.html`, add the button after **Save**:

   ```html
         <button id="save">Save</button>
         <button id="export">Export</button>
   ```

1. In `app.js`, call the function:

   ```js
   document.querySelector("#export").addEventListener("click", async () => {
     status.textContent = await window.exportNotes();
   });
   ```

1. Run the application, save a note, and click **Export**. Pick a location in the dialog, and the
   status line shows where the file went.

## Step 6: Keep the application in the tray

A tray icon keeps the application running after its window is hidden. A global shortcut works
while another application has the keyboard. In this step, closing the window hides it, and the
tray menu or a shortcut brings it back.

1. Save a 32 by 32 pixel PNG image as `src/main/resources/app/tray.png`.

1. In `Main.java`, add `.closeAction(CloseAction.HIDE)` to the builder in `main`, before
   `.build()`:

   ```java
             .decorated(false)
             .closeAction(CloseAction.HIDE)
             .resource("app/index.html")
   ```

1. At the end of `setUp`, add the tray icon and the shortcut:

   ```java
   Application application = window.application();
   application.tray(
       "app/tray.png",
       new TrayMenuItem("Show notes", window::focus),
       new TrayMenuItem("Quit", application::quit));
   application.globalShortcut("CmdOrCtrl+Alt+N", window::focus);
   ```

1. Add the imports:

   ```java
   import dev.ivchenko.lwjwae.CloseAction;
   import dev.ivchenko.lwjwae.tray.TrayMenuItem;
   ```

1. Run the application and close the window. The application keeps running in the tray. Click
   **Show notes** in the tray menu, or press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>
   (<kbd>Command</kbd>+<kbd>Option</kbd>+<kbd>N</kbd> on macOS), to bring the window back. Click
   **Quit** to end the application.

`CmdOrCtrl` stands for <kbd>Command</kbd> on macOS and <kbd>Ctrl</kbd> on other platforms. On
Wayland, the desktop asks the user to confirm a global shortcut the first time. If another
application holds the shortcut, `globalShortcut` throws `ShortcutUnavailableException`.

## Package the application

To build a distribution that runs with the Java runtime of the user, run the following command:

```sh
./gradlew installDist
```

The application is in `build/install/notes`. Start it with `bin/notes`, or with `bin/notes.bat`
on Windows.

To build a native executable that needs no Java runtime, use GraalVM:

1. In `build.gradle.kts`, add the GraalVM Native Build Tools plugin and configure it:

   ```kotlin
   plugins {
       application
       id("org.graalvm.buildtools.native").version("0.11.3")
   }

   graalvmNative {
       toolchainDetection = true
       binaries {
           named("main") {
               imageName = "notes"
               javaLauncher = javaToolchains.launcherFor {
                   languageVersion = JavaLanguageVersion.of(25)
                   vendor = JvmVendorSpec.GRAAL_VM
               }
               buildArgs.add("--enable-native-access=ALL-UNNAMED")
           }
       }
   }
   ```

1. Add the pages to the image. In
   `src/main/resources/META-INF/native-image/com.example/notes/reachability-metadata.json`,
   list them:

   ```json
   {
     "resources": [
       {
         "glob": "app/**"
       }
     ]
   }
   ```

   The lwjwae modules ship the metadata of their own native calls, so the pages are the only
   thing that you add.

1. Build the executable:

   ```sh
   ./gradlew nativeCompile
   ```

   The executable is `build/native/nativeCompile/notes`. On Windows, run the build from a
   Developer Command Prompt of Visual Studio, which `native-image` needs.

## What's next

- Pass Java objects instead of strings: add a codec from
  [lwjwae-codecs](https://github.com/fakeivchenko/lwjwae-codecs), and use
  `bind(name, Class, handler)` and `emit(name, Object)`.
- Develop the page with hot reload: set `ApplicationParameters.devServerUrl()` to a Vite or
  webpack development server, and every window loads the page from it.
- Read the [README](https://github.com/fakeivchenko/lwjwae#readme) for the whole API: more
  windows, transparent windows, the clipboard, screens, notifications, a single instance, and
  calls that stream bytes.
