## Remote debugging with GDB and gdbserver

The overall workflow is as described in [Remote debugging with GDB and gdbserver](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-app's-native-code#remote-debugging-with-gdb-and-gdbserver). The only difference is that you have to manually build your engine and embedder from source.

1. [Build the engine and embedder from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) (in either debug or release mode). Before running the build, modify the `build/config/compiler/BUILD.gn` file as follows to embed extra [debug information](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html) (`g2`) in the output binaries.

   ```patch
   @@ -907,6 +903,6 @@ config("minimal_symbols") {
  
    config("no_symbols") {
      if (!is_win) {
   -    cflags = [ "-g0" ]
   +    cflags = [ "-g2" ]
      }
    }
   ```

1. Once the build is done, copy **stripped** build artifacts into flutter-tizen's cached artifacts directory (`flutter-tizen/flutter/bin/cache/artifacts/engine`). You will also see **unstripped** binary files (`so.unstripped`) in the output directory. Those files will be used later.

1. Build and install your app. Then, [start remote debugging via gdbserver](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-app's-native-code#remote-debugging-with-gdb-and-gdbserver).

1. Once GDB is connected to the gdbserver, find the base addresses of the engine and embedder using `info share`. In the following example, the addresses are `0xb53ee540` and `0xb74d7030`.

   ```sh
   (gdb) info share
   0xb53ee540  0xb5fe6719  Yes (*)     target:/opt/usr/globalapps/com.example.my_app/bin/../lib/libflutter_engine.so
   0xb74d7030  0xb7537b79  Yes (*)     target:/opt/usr/globalapps/com.example.my_app/bin/../lib/libflutter_tizen_mobile.so
   ```

1. Use the addresses to read symbol information from unstripped binaries in the host file system.

   ```sh
   (gdb) add-symbol-file /path/to/so.unstripped/libflutter_engine.so 0xb53ee540
   (gdb) add-symbol-file /path/to/so.unstripped/libflutter_tizen_mobile.so 0xb74d7030
   ```

   Note: If you're connecting from VS Code, you can run GDB commands through the [VS Code Debug Console](https://code.visualstudio.com/docs/cpp/cpp-debug#_gdb-lldb-and-lldbmi-commands-gdblldb) (`-exec info share`, `-exec add-symbol-file`).

## Local debugging with LLDB

Note: LLDB is available for **rooted** devices (such as a mobile emulator) only.

1. Download and install LLDB (or GDB) by referring to [Installation](https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-app's-native-code#installation).

1. Also install debug packages for system libraries (e.g. `ecore-core-debuginfo`) as necessary.

1. [Build the engine and embedder from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) and copy **unstripped** build artifacts (`so.unstripped`) into flutter-tizen's cached artifacts directory (`flutter-tizen/flutter/bin/cache/artifacts/engine`).

   Note: If you want to include extra debug information in the artifacts, see step 1 in the [previous section](#remote-debugging-with-gdb-and-gdbserver). Make sure your device has enough disk space.

1. Build and run your app.

1. Attach LLDB to the running app.

   ```sh
   $ sdb root on
   $ sdb shell
   bash-3.2# lldb -p [PID]
   ```

1. Load symbol data if you installed any debug package in step 2. For example, if you installed the `ecore-core-debuginfo` package, run

   ```sh
   (lldb) add-dsym /usr/lib/debug/usr/lib/libecore.so.1.25.0.debug
   ```
