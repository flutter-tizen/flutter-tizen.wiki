## Debugging with lldb

Note: You need a **rooted** device (such as a wearable emulator) to install and work with lldb.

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

   You can skip this step if you don't want to debug the Flutter engine or embedder, but only want to debug the runner or plugins code.

   Note: You can also enable the **checked mode** by providing the `--unoptimized` option to `gn`, but it will remarkably affect performance.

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

## Tracing engine events with DevTools

Source: https://github.com/flutter-tizen/engine/issues/95

You can skip steps 1-2 and 6-7 if you don't want to trace native events but only want to trace events from Dart code (framework).

1. [Build the engine from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) in **profile mode**. Before running the build, make sure to enable the `enable_profiling` flag by applying [**this patch**](https://github.com/flutter-tizen/engine/commit/1c0b087169790d30c0bdde1e62f8effb852fbbd5).

1. Once the build is done, find unstripped binaries (`so.unstripped`) from the output directory, and copy them to the tool's artifacts directory (`[flutter-tizen]/flutter/bin/cache/artifacts/engine`).

1. Build and run your app in profile mode.

   ```sh
   flutter-tizen run --profile
   ```

1. Open [DevTools](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md#opening-devtools-in-browser) and go to the **Performance** tab.

1. Let your app draw some frames and click one of the colored bars displayed in the FPS chart.

   <img src="https://user-images.githubusercontent.com/40190588/143814802-9057f678-4e18-4d87-9bff-e1cf8664ae02.png" width="901">

1. Click **CPU Flame Chart** in the below CPU Profile view. In the top right of the view, click the Filter icon (![image](https://user-images.githubusercontent.com/40190588/143815978-82f231b9-59d0-4662-94c3-51193206929e.png)) and make sure **Hide Native code** is unchecked.

   <img src="https://user-images.githubusercontent.com/40190588/143815297-f796d20d-70d3-4ae0-a804-9217f640a132.png" width="320">

1. Check if native symbols are displayed correctly in the CPU Flame Chart.
