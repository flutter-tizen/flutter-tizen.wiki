## Getting the latest engine/embedder

Pre-built engine and embedder artifacts are typically released every 2-5 weeks on https://github.com/flutter-tizen/engine/releases. If you want to test a new feature that hasn't been released, you can manually download beta builds from our CI server as follows. Beware that the beta builds are untested and unstable, and may have bugs or incompatible API changes.

1. Find a commit that you want to test from [flutter-tizen/engine's commit list](https://github.com/flutter-tizen/engine/commits), click the check mark (✔️), and click **Details**.

   ![engine-1](https://user-images.githubusercontent.com/40190588/120059372-298d1b80-c08c-11eb-9d06-8b58dc866d8f.png)

1. Click **View more details on Azure Pipelines** and find a **build ID** from the opened page. For example, the build ID is `676` if the page's URL is like:

   ```
   https://dev.azure.com/flutter-tizen/flutter-tizen/_build/results?buildId=676&view=results
   ```

1. Replace `676` with the build ID you found in the previous step from the following command and run.

   ```sh
   TIZEN_ENGINE_AZURE_BUILD_ID=676 flutter-tizen precache --tizen
   ```

   The artifacts will be automatically downloaded to the `[flutter-tizen]/flutter/bin/cache/artifacts/engine` directory.

1. Done. You can now build your app using the `flutter-tizen run` command.

## Running flutter-tizen on WSL (Windows Subsystem for Linux)

**Note:** Use **WSL1** if you want to use Tizen emulators or your Tizen devices are connected via USB, since **WSL2** doesn't support USB pass-through.

1. (Windows) Install [Tizen Studio](https://developer.tizen.org/development/tizen-studio/download) using the GUI installer. If you plan to test Flutter apps on Tizen emulators, you may also install emulator packages using _Package Manager_.

1. (Linux) Install Tizen Studio using the CLI installer. On Ubuntu 20.04, for example:

   ```sh
   # Install dependencies.
   sudo apt update
   sudo apt install wget pciutils zip libncurses5 python libpython2.7

   # Download and install Tizen Studio.
   wget http://download.tizen.org/sdk/Installer/tizen-studio_4.1/web-cli_Tizen_Studio_4.1_ubuntu-64.bin
   chmod a+x web-cli_Tizen_Studio_4.1_ubuntu-64.bin
   ./web-cli_Tizen_Studio_4.1_ubuntu-64.bin --accept-license

   # Install required packages using package-manager-cli.
   ~/tizen-studio/package-manager/package-manager-cli.bin install --accept-license \
     NativeCLI NativeToolchain-Gcc-9.2 Certificate-Manager \
     WEARABLE-4.0-NativeAppDevelopment-CLI cert-add-on
   ```

1. (Linux) Install [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/linux-install.md#installing-flutter-tizen) and add to your PATH.

1. (Linux) Verify by running the `doctor` command.

   ```
   $ flutter-tizen doctor
   [✓] Flutter (Channel unknown, 2.2.1, on Linux, locale C.UTF-8)
   [✓] Tizen toolchain - develop for Tizen devices
   [✗] Android toolchain - develop for Android devices
       ✗ Unable to locate Android SDK.
   [!] Android Studio (not installed)
   [✓] Connected device (2 available)
   ```

Note: If you have an issue with signing a TPK and installing onto your Tizen device, see [TPK installation troubleshooting](https://github.com/flutter-tizen/flutter-tizen/wiki/TPK-installation-troubleshooting).

## Debugging the engine with lldb

Note: You need a rooted device or emulator.

1. Download and install the `lldb` RPM package. (Contact [me](https://github.com/swift-kim) if you need help.)
1. Also install debug symbol packages for system libraries if necessary (e.g. `ecore-core-debuginfo`).
1. [Build the engine from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source) and find unstripped binaries (`so.unstripped`) from the output directory.
1. Copy the unstripped binaries into the tool's artifacts directory (`[flutter-tizen]/flutter/bin/cache/artifacts/engine`).
1. Open the sdb shell and attach to a running loader process. For example,<p>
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
1. Load necessary symbol information if you've installed any debug symbol package. For example, if you installed the `ecore-core-debuginfo` package,<p>
   ```sh
   (lldb) add-dsym /usr/lib/debug/usr/lib/libecore.so.1.25.0.debug
   ```
1. Build and run your app.
1. Set a breakpoint or send an interrupt signal to pause the app. Use the `bt` command to see the current stack trace. See the [GDB to LLDB command map](https://lldb.llvm.org/use/map.html) for other available commands.
