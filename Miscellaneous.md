## Getting the latest engine build

flutter-tizen engines are typically released every 2-3 weeks in https://github.com/flutter-tizen/engine/releases. If you want to test a feature that hasn't yet been released, you may manually download the engine artifacts from the CI pipelines as follows.

1. Click the check mark (✔️) on a commit in https://github.com/flutter-tizen/engine/commits, click _Details_, and click _View more details on Azure Pipelines_.

   ![engine-1](https://user-images.githubusercontent.com/40190588/120059372-298d1b80-c08c-11eb-9d06-8b58dc866d8f.png)

1. Go to the artifacts page (_n published_).

   ![engine-2](https://user-images.githubusercontent.com/40190588/120059374-2abe4880-c08c-11eb-99c3-ccc13fe44293.png)

1. Download the release artifacts.

   ![engine-3](https://user-images.githubusercontent.com/40190588/120059376-2b56df00-c08c-11eb-9f91-f3842c687390.png)

1. Unzip `release.zip`, and unzip all `tizen-*.zip` files into the `flutter-tizen/flutter/bin/cache/artifacts/engine` directory. Existing artifacts in the directory (e.g. `tizen-arm-release`) will be overwritten.

1. Done. You can now build your app with the `flutter-tizen` command.

Beware that these engine builds are untested/unstable and may have bugs or incompatible API changes.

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

## Commands for internal developers

### Building a plugin into a shared object from source

A bash command for building a Tizen plugin explicitly from source:

```sh
USER_SRCS=`dirname $(which flutter)`/cache/artifacts/engine/tizen-common/cpp_client_wrapper/*.cc \
tizen build-native -C Release -a arm -c llvm-10.0 -r wearable-4.0-arm.flutter -e \
"-lflutter_tizen_wearable \
-std=c++17 \
-L`dirname $(which flutter)`/cache/artifacts/engine/tizen-arm-release \
-I`dirname $(which flutter)`/cache/artifacts/engine/tizen-common/cpp_client_wrapper/include \
-I`dirname $(which flutter)`/cache/artifacts/engine/tizen-common/public" \
-- [project directory containing project_def.prop]
```

- Make sure the `flutter-tizen/flutter/bin` directory has been added to your PATH.
- The `tizen` CLI executable must be in your PATH.
- The command can be customized as you need, for example:
  - `-a arm` can be replaced with `-a x86` (x86) or `-a aarch64` (arm64).
  - `-r wearable-4.0-arm` can be replaced with `-r wearable-4.0-x86` (x86) or `-r wearable-4.0-arm64` (arm64).
  - `tizen-arm-release` can be replaced with `tizen-x86-release` (x86) or `tizen-arm64-release` (arm64).
- The `-r` option should be omitted when building for Tizen 6.0 or above (e.g. `profile` is set to `common-6.0` in `project_def.prop`).
