Your app may contain some native (C/C++) source code if the app language is C++ or it depends on one or more native plugins. A source-level debugger like GDB/LLDB can be used to debug your native code, e.g. by setting breakpoints and examining variables.

**See also**

- [Debugging apps](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md) (Dart debugging)
- [Debugging and profiling the engine](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-and-profiling-the-engine) (for engine and embedder developers)

## Support status

**Device type**

| | GDB | LLDB | Remarks |
|:-:|:-:|:-:|-|
| **TV device** | ❌ | ❌ | Except development boards |
| **Non-TV device (normal)** | ✔️ | ❌ |
| **Non-TV device (rooted)** | ✔️ | ✔️ | Including Tizen emulators |

**App language**

| | GDB | LLDB |
|:-:|:-:|:-:|
| **C++ (native app)** | ✔️ | ✔️ |
| **C# (.NET app)** | ❌ | ✔️ |

Note that LLDB is applicable for local (CLI) debugging only and requires a super user privilege. If your app's current langauge is **C#**, you may (temporarily) switch the language to C++ to enable GDB support:

```sh
# Go to your app project directory.
$ cd my_app

# Back up the "tizen" directory.
$ mv tizen tizen_csharp

# Create the project again.
$ flutter-tizen create --tizen-language cpp .
```

## Remote debugging with GDB and gdbserver

### Starting gdbserver

Note: If your device is rooted, make sure to `sdb root off` before proceeding.

1. Start an app that you want to debug using the `flutter-tizen run` command (in debug mode).

   Note: You can debug an already running app **only if** it has been launched without a loader process. To launch an app without a loader process, use `app_launcher -e [APP_ID]` or set the `direct-launch` metadata value to `yes` in your `tizen-manifest.xml`:

   ```xml
   <metadata key="http://tizen.org/metadata/direct-launch" value="yes"/>
   ```

   Do not include this metadata when you create a release build of your app as it affects the app's startup performance.

1. Once the app launches, press the `D` key to detach from the app (or open a new console window).

1. Run `flutter-tizen debug-native` in the app project directory.

   ```sh
   $ flutter-tizen debug-native
   gdbserver is listening for a debug connection on port 34483.

   Keep this program running until your debug session is closed.

   GDB launch command:
   ...

   Using the VS Code debugger:
   ...
   ```

   If successful, you will see a message that says **gdbserver** is listening for a debug connection. You can start GDB either from the command line (for CLI debugging) or by using VS Code's built-in debugger (for GUI debugging) to connect to the gdbserver.

### Connecting from the command line

Open another console window and enter the provided GDB launch command.

```sh
$ /path/to/gdb /path/to/runner [options] -ex "target remote :[port]"
GNU gdb (GDB) 8.3.1
Copyright (C) 2019 Free Software Foundation, Inc.
...
Remote debugging using :46309
Reading /lib/ld-linux.so.3 from remote target...
Reading /lib/ld-2.24.so.debug from remote target...
...
0xb77a8a49 in __kernel_vsyscall ()
Reading symbols from target:/opt/usr/globalapps/com.example.my_app/bin/../lib/libflutter_tizen_mobile.so...
Reading symbols from target:/opt/usr/globalapps/com.example.my_app/bin/../lib/libflutter_plugins.so...
(gdb)
```

Once a debug session starts and the debugger is connected to the remote gdbserver, you can start debugging by typing any GDB command (such as `bt` and `break`) in the debugger console.

### Connecting from VS Code

1. Launch VS Code and install the [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extension if it's not installed.

1. Open your app project folder (or add to the workspace).

1. Click the **Run and Debug** icon in the left menu bar, and make sure **flutter-tizen: gdb** is selected as an active debug configuration.

   ![Debug configuration](https://user-images.githubusercontent.com/40190588/147911816-579a8f29-38d9-4dce-970d-31c051396141.png)

   Note: If you can't find **flutter-tizen: gdb** in the configuration list, it is likely that gdbserver hasn't launched successfully, or the folder you opened in VS Code is not an app project folder.

1. Click the Run (▷) button or press `F5` to start debugging. Once a debug session starts, the **Debug toolbar** will appear on the top of the editor. (It might take a while for the debugger to connect to the remote gdbserver according to your connection bandwidth.)

### Troubleshooting

- **Connection reset by peer / Remote connection closed**

  ```sh
  Remote debugging using :29991
  Remote communication error.  Target disconnected.: Connection reset by peer.
  No loaded shared libraries match the pattern `/opt/usr/globalapps'.
  (gdb)
  ```
  ```sh
  Remote debugging using :13288
  Remote connection closed
  No loaded shared libraries match the pattern `/opt/usr/globalapps'.
  (gdb)
  ```

  gdbserver failed to attach to the app. Restarting the app may fix the problem (close the running app and run `flutter-tizen run` or `app_launcher -e`).

- **No loaded shared libraries match the pattern**

  ```sh
  Remote debugging using :29991
  Reading /lib/ld-linux.so.3 from remote target...
  warning: File transfers from remote targets can be slow. Use "set sysroot" to access files locally instead.
  Reading /lib/ld-linux.so.3 from remote target...
  0xf69dc038 in ?? ()
  No loaded shared libraries match the pattern `/opt/usr/globalapps'.
  (gdb) info shared
  From        To          Syms Read   Shared Object Library
  0xf7341840  0xf735c990  No          target:/lib/ld-linux.so.3
  (gdb)
  ```

  The app has been launched from a loader process. Restarting the app will fix the problem.

- **remote failure reply**

  ```sh
  Remote debugging using :29991
  warning: Remote failure reply: E01
  Could not read registers; remote failure reply 'E01'
  (gdb)
  ```

  Rebooting the device will fix the problem.

- **received signal SIGABRT, Aborted**

  ```sh
  Continuing.

  Thread 13 received signal SIGABRT, Aborted.
  [Switching to Thread 8777.8792]
  0xf70c7e98 in ?? () from target:/lib/libc.so.6
  (gdb)
  ```

  Restarting the app may fix the problem. If the problem persists, open an issue in this repository.

## Debugging with LLDB

Note: LLDB can be installed on **rooted** devices (such as a mobile emulator) only.

1. Download the LLDB RPM package for your target device from the [Tizen package repository](http://download.tizen.org/snapshots/tizen). For example, if your device is a mobile 6.5 emulator, you should download the `lldb-5.0.2-*.i686.rpm` file from [Tizen 6.5 base packages for i686](http://download.tizen.org/snapshots/tizen/6.5-base/latest/repos/standard/packages/i686).

1. Install the downloaded package to the device.

   ```sh
   $ sdb root on
   $ sdb push [.rpm] /tmp
   $ sdb shell
   bash-3.2# mount -o remount,rw /
   bash-3.2# rpm -Uvh --force /tmp/[.rpm]
   bash-3.2# rm /tmp/[.rpm]
   ```

1. Build and run your app in debug mode.

1. Find the process ID (PID) of the running app. In the following example, the PID is `6691`.

   ```sh
   $ sdb shell app_launcher -S
        appId (PID)
         ...
         com.example.my_app (6691)
   ```

1. Attach LLDB to the running app using the PID.

   ```sh
   bash-3.2# lldb -p [PID]
   ```

   You can now start debugging by typing any LLDB command (such as `bt` and `b`) in the debugger console. If you're not familiar with LLDB and LLDB commands, see the [GDB to LLDB command map](https://lldb.llvm.org/use/map.html).
