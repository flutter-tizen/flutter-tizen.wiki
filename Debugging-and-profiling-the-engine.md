## Debugging with lldb

Note: You need a **rooted device** (such as a wearable emulator) to use lldb.

You can skip step 3 if you don't need to debug the Flutter engine or embedder, but only want to debug the runner or plugins code.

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
1. [Build the engine from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) and find unstripped build artifacts (`so.unstripped`) from the output directory. Copy the artifacts into the tool's artifacts directory (`[flutter-tizen]/flutter/bin/cache/artifacts/engine`).

   Note: You can also enable the **checked mode** by providing the `--unoptimized` option to `gn`, but it will affect performance noticeably. Use it only if you understand what you're doing.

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

1. Load symbol data if you installed any debug symbol package in step 2. For example, if you installed the `ecore-core-debuginfo` package, run

   ```sh
   (lldb) add-dsym /usr/lib/debug/usr/lib/libecore.so.1.25.0.debug
   ```

1. Build and run your app.
1. Let your app crash or pause the app by setting a breakpoint according to your debugging scenario. Use the `bt` command to see the current stack trace. See the [GDB to LLDB command map](https://lldb.llvm.org/use/map.html) for more available commands.

## Profiling app startup with Linux perf

Note: You need a **rooted device** (such as a [Raspberry Pi](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/configure-device.md#raspberry-pi)) to use perf. You can't use emulators for profiling purposes because Dart doesn't support x86 AOT.

### Building perf

1. Download the kernel source code for your target device (e.g. [`platform/kernel/linux-rpi`](https://git.tizen.org/cgit/platform/kernel/linux-rpi) for Raspberry Pi 4) and checkout a proper branch.

1. Locate the perf tool (`tools/perf`) in the kernel source code. We will cross build it via Docker ARM emulation. You can alternatively use GBS if you're familiar with it.

1. Install Docker and QEMU packages on your host machine by referring to [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu) and [Running and Building ARM Docker Containers on x86](https://www.stereolabs.com/docs/docker/building-arm-container-on-x86).

1. Run a Docker container of your device's architecture. For example, if your device is an arm64 Raspberry Pi, run

   ```sh
   docker run --rm -ti --platform linux/arm64 -v [path_to_repo]:/linux-rpi arm64v8/debian:buster bash
   ```

1. Build perf by running the following commands.

   ```sh
   apt update
   apt install make gcc bison flex
   apt install libelf-dev libdw-dev systemtap-sdt-dev libunwind-dev \
               libssl-dev python3 libiberty-dev libzstd-dev libcap-dev
   cd /linux-rpi/tools/perf
   make clean
   make
   ```

1. Once the build is done, copy the output file (`perf`) to your device.

   ```sh
   sdb root on
   sdb push perf /home/owner/perf
   ```

### Collecting perf data

1. Build your app in release mode with unstripped engine and embedder artifacts (by referring to [Debugging with lldb](#debugging-with-lldb)) and install to your device.

1. Open the sdb shell and type the following commands as root. Set `ELM_PROFILE` to another value if you're not using the `common` profile.

   ```sh
   echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
   export ELM_ENGINE=wayland_egl
   export ELM_DISPLAY=wl
   export HOME=/opt/usr/home/owner
   export ELM_PROFILE=common
   export XDG_RUNTIME_DIR=/run/user/5001
   export DBUS_SESSION_BUS_ADDRESS="kernel:path=/sys/fs/kdbus/5001-user/bus;unix:path=/run/user/5001/bus"
   ```

1. Launch your app under perf. For example, if your app is a native app and its app ID is `io.flutter.demo.gallery`, run

   ```sh
   cd /home/owner
   AUL_APPID=io.flutter.demo.gallery ./perf record -v -F 5000 -g /opt/usr/globalapps/io.flutter.demo.gallery/bin/runner
   ```

   Note: In case of a .NET application, replace `/opt/usr/.../runner` with `dotnet-launcher --standalone /opt/usr/.../Runner.dll`.

1. Once the app appears on your screen, stop tracing by pressing `Ctrl`+`C`.

1. Convert the raw sampling data (`perf.data`) into a script file.

   ```sh
   ./perf script > perf.script
   ```

1. Copy the file to your host machine.

   ```sh
   sdb pull /home/owner/perf.script
   ```

### Visualizing the perf data

The recorded perf data can be opened by [various tools](https://www.markhansen.co.nz/profiler-uis) available online. Among them, the following two are recommended.

1. [**Firefox Profiler**](https://profiler.firefox.com)

   Drag and drop the `perf.script` file into the Firefox Profiler [web UI](https://profiler.firefox.com).

   <img src="https://user-images.githubusercontent.com/40190588/143826206-e02415e1-5281-4a22-9f06-374eb315145c.png" width=600>

1. [**FlameGraph**](https://github.com/brendangregg/FlameGraph)

   Clone [the repository](https://github.com/brendangregg/FlameGraph) and run the following commands to convert `perf.script` into a `.svg` file which can be opened by your browser.

   ```
   cat perf.script | ./stackcollapse-perf.pl > out.perf-folded
   cat out.perf-folded | ./flamegraph.pl > perf-kernel.svg
   ```

   <img src="https://user-images.githubusercontent.com/40190588/143825154-4b51a6a4-c9ed-4ef9-a2d0-85317dd67edf.png" width=600>

## Tracing the engine with DevTools

You can skip steps 1-2 and 6-7 if you don't need native stack traces but only want to trace events from Dart code (framework).

**Caution**: The following method doesn't work as of Flutter 2.5.3. Native symbols will not be resolved even though you apply the following or any other method suggested in https://github.com/flutter-tizen/engine/issues/95.

1. [Build the engine from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) in **profile mode**. Before running the build, make sure to enable the `enable_profiling` flag by applying [**this patch**](https://github.com/flutter-tizen/engine/commit/1c0b087169790d30c0bdde1e62f8effb852fbbd5).

1. Once the build is done, find unstripped build artifacts (`so.unstripped`) from the output directory, and copy them to the tool's artifacts directory (`[flutter-tizen]/flutter/bin/cache/artifacts/engine`).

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

1. You can also use the **CPU Profiler** tab if you want to profile the app only for a specific duration. See [Flutter Docs: CPU Profiler view](https://docs.flutter.dev/development/tools/devtools/cpu-profiler) for details.
