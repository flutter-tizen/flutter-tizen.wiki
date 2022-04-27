This page is mainly for contributors of this project. If you want to debug your **app**'s code, you might read:

- [Debugging apps](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md) (debugging Dart code)
- [Debugging app's native code](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-app's-native-code) (debugging native code, including plugins)

## Remote debugging with GDB and gdbserver

The overall workflow is as described in [Debugging app's native code](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-app's-native-code#remote-debugging-with-gdb-and-gdbserver). The only difference is that you need to generate debug symbols by building the engine and embedder manually from source.

Note: You can skip the build process and instead use symbols available from the [engine release page](https://github.com/flutter-tizen/engine/releases). However, those published symbols contain only limited [debug information](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html) (`g0`) that might not be sufficient for general purpose debugging.

1. [Build the engine and embedder from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) (in either debug or release mode). Before running the build, modify the `build/config/compiler/BUILD.gn` file as follows to generate extra debug information (`g2`).

   ```patch
   @@ -907,6 +903,6 @@ config("minimal_symbols") {
  
    config("no_symbols") {
      if (!is_win) {
   -    cflags = [ "-g0" ]
   +    cflags = [ "-g2" ]
      }
    }
   ```

1. Once the build is done, copy **stripped** build artifacts (`libflutter_*.so`) into flutter-tizen's cached artifacts directory (`flutter-tizen/flutter/bin/cache/artifacts/engine`). You will also see **unstripped** binaries (`so.unstripped/*`) in the output directory. Those files will be used in later steps.

1. Build and install your app. Then, [start remote debugging via gdbserver](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-app's-native-code#remote-debugging-with-gdb-and-gdbserver).

1. Once GDB is connected to the gdbserver, find the base addresses of the engine and embedder using the `info share` command. In the following example, the addresses are `0xb53ee540` and `0xb74d7030`.

   ```sh
   (gdb) info share
   0xb53ee540  0xb5fe6719  Yes (*)   target:/opt/usr/globalapps/com.example.my_app/lib/libflutter_engine.so
   0xb74d7030  0xb7537b79  Yes (*)   target:/opt/usr/globalapps/com.example.my_app/lib/libflutter_tizen_mobile.so
   ```

1. Use the addresses to read symbol information from **unstripped** binaries you generated in the above (use the host file system paths).

   ```sh
   (gdb) add-symbol-file /path/to/so.unstripped/libflutter_engine.so 0xb53ee540
   (gdb) add-symbol-file /path/to/so.unstripped/libflutter_tizen_mobile.so 0xb74d7030
   ```

   Note: If you're connecting from VS Code, you can run GDB commands through the [VS Code Debug Console](https://code.visualstudio.com/docs/cpp/cpp-debug#_gdb-lldb-and-lldbmi-commands-gdblldb) (`-exec info share`, `-exec add-symbol-file`).

### Starting an app in a paused state

If you want to set breakpoints or run GDB commands before an app starts, you should manually launch gdbserver as follows.

1. Forward free ports for establishing a debug connection. We'll use `29991` in this example.

   ```sh
   $ sdb forward tcp:29991 tcp:29991
   ```

1. Close the target app if it's already running, and launch the app under gdbserver using the `sdb launch` command.

   ```sh
   $ sdb launch -a "com.example.my_app" -p -e -m debug -P 29991
   ... successfully launched pid = 29707 with debug 0
   ```

   Press `Ctrl`+`C` if the command doesn't automatically return.

   Caution: Make sure to enclose the app ID with quotation marks (`""`).

1. Run `flutter-tizen-gdb` with the `-p` (debug port) option.

   ```sh
   $ flutter-tizen-gdb -p 29991
   ```

1. Start a debug session either from the command line or VS Code. You can enter `c` to resume the app from the paused state.

   ```sh
   ...
   0xb774fae0 in ?? () from target:/lib/ld-linux.so.2
   (gdb) b OnResume
   Breakpoint 1 at 0x8008cdea: file flutter_app.cc, line 58.
   (gdb) c
   ...
   Thread 1 hit Breakpoint 1, FlutterApp::OnResume (this=0xbf9dba18) at flutter_app.cc:58
   (gdb) bt
   ```

## Local debugging with LLDB

Note: LLDB is available for **rooted** devices (such as a mobile emulator) only.

1. Download and install LLDB (or GDB) by referring to [Installation](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-app's-native-code#installation).

1. Also install debug packages for system libraries (e.g. `ecore-core-debuginfo`) as necessary.

1. Build the engine and embedder from source by referring to step 1 in the [previous section](#remote-debugging-with-gdb-and-gdbserver).

1. Install **stripped** build artifacts into flutter-tizen's cached artifacts directory by referring to step 2 in the [previous section](#remote-debugging-with-gdb-and-gdbserver). Also copy **unstripped** binaries (which contain debug information) to your device as follows.

   ```sh
   $ sdb push /path/to/so.unstripped/libflutter_*.so /tmp
   ```

1. Build and run your app.

1. Attach LLDB to the running app.

   ```sh
   $ sdb root on
   $ sdb shell
   bash-3.2# lldb -p [PID]
   ```

1. Load symbol information of the engine and embedder using **unstripped** binaries you copied in step 4.

   ```sh
   (lldb) add-dsym /tmp/libflutter_engine.so
   symbol file '/tmp/libflutter_engine.so' has been added to ...
   (lldb) add-dsym /tmp/libflutter_tizen_mobile.so
   symbol file '/tmp/libflutter_tizen_mobile.so' has been added to ...
   ```

   Note: You can skip this step if you copied **unstripped** binaries to flutter-tizen's cached artifacts directory. Make sure your device has enough disk space (`/opt/usr`).

1. Also load additional symbol data if you installed any debug package in step 2. For example, if you installed the `ecore-core-debuginfo` package, run

   ```sh
   (lldb) add-dsym /usr/lib/debug/usr/lib/libecore.so.1.25.0.debug
   ```
