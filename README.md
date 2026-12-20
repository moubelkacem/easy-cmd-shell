# EasyCmdShell

A Windows desktop app that gives every development project its own PowerShell console and a sidebar of ready-made commands.

Import a project folder and the app detects what it is (Flutter, Dart, .NET, Node.js, React, Angular, Android, Tauri, Git) from its files. It opens a real, interactive PowerShell console in that folder and lists the commands that fit the project. Click a command, for example **Flutter › Get packages**, and it runs in the active console as if you had typed it. Interactive tools such as `flutter run` (hot reload with `r` / `R`) work normally.
