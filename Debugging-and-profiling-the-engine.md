## Debugging with lldb

Note: You need a rooted device (such as a wearable emulator) to install and work with lldb.

1. Download and install the `lldb` RPM package. For example, if you're using a mobile 6.5 emulator, download `lldb-5.0.x-y.z.i686.rpm` from [the Tizen package repository](https://download.tizen.org/snapshots/tizen/6.5-base/latest/repos/standard/packages/i686), and run the following commands.

   ```sh
   $ sdb root on
   $ sdb push [.rpm] /tmp
   $ sdb shell
   bash-3.2# mount -o remount,rw /
   bash-3.2# rpm -Uvh --force /tmp/[.rpm]
   bash-3.2# rm /tmp/[.rpm]
   ```

1. Also install [debug symbol packages](https://download.tizen.org/snapshots/tizen/6.5-base/latest/repos/standard/debug) for system libraries if necessary (e.g. `ecore-core-debuginfo`).
1. [Build the engine from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) and find unstripped binaries (`so.unstripped`) from the output directory. Copy the unstripped binaries into the tool's artifacts directory (`[flutter-tizen]/flutter/bin/cache/artifacts/engine`).

   You can skip this step if you don't want to debug the Flutter engine or embedder, but want to debug the runner or plugins code.

1. Open the sdb shell and attach lldb to a running loader process. For example,

   ```sh
   bash-3.2# ps -ef | grep loader
   owner     9640  2595  0 11:52 ?        00:00:00 /usr/bin/dotnet-loader     0
   bash-3.2# lldb -p 9640
   (lldb) process attach --pid 9640
   Process 9640 stopped
   (lldb) c
   Process 9640 resuming
   (lldb)
   ```

   You can also attach to an app process if the app is already running.

1. Load necessary symbol information if you installed any debug symbol package in step 2. For example, if you installed the `ecore-core-debuginfo` package, run

   ```sh
   (lldb) add-dsym /usr/lib/debug/usr/lib/libecore.so.1.25.0.debug
   ```

1. Build and run your app.
1. Set a breakpoint or send an interrupt to pause the app if necessary. Use the `bt` command to see the current stack trace. See the [GDB to LLDB command map](https://lldb.llvm.org/use/map.html) for more available commands.

Contact [@swift-kim](https://github.com/swift-kim) if you need any help.
