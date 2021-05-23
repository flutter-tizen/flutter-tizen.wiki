## Running flutter-tizen on WSL (Windows Subsystem for Linux)

1. (Windows) Install [Tizen Studio](https://developer.tizen.org/development/tizen-studio/download) using the GUI installer. If you plan to test Flutter apps on Tizen emulators, you may also install emulator packages using _Package Manager_.

1. (Linux) Install Tizen Studio using the CLI installer. For example:

   ```sh
   # Install dependencies.
   sudo apt update
   sudo apt install wget pciutils zip libncurses5 python libpython2.7

   # Download and install Tizen Studio.
   wget http://download.tizen.org/sdk/Installer/tizen-studio_4.1/web-cli_Tizen_Studio_4.1_ubuntu-64.bin
   chmod a+x web-cli_Tizen_Studio_4.1_ubuntu-64.bin
   ./web-cli_Tizen_Studio_4.1_ubuntu-64.bin --accept-license

   # Install required packages using package-manager-cli.
   ~/tizen-studio/package-manager/package-manager-cli.bin install \
     NativeCLI NativeToolchain-Gcc-9.2 Certificate-Manager \
     WEARABLE-4.0-NativeAppDevelopment-CLI cert-add-on
   ```

1. (Linux) Install [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/linux-install.md#installing-flutter-tizen) and add to your PATH.

1. (Linux) Verify by running the `doctor` command.

   ```
   $ flutter-tizen doctor
   [✓] Flutter (Channel unknown, 1.22.0-12.1.pre, on Linux, locale C.UTF-8)
   [✗] Android toolchain - develop for Android devices
       ✗ Unable to locate Android SDK.
   [✓] Tizen toolchain - develop for Tizen devices
   [!] Android Studio (not installed)
   [✓] Connected device (2 available)
   ```

## Commands for internal developers

### Building a plugin into a shared object from source

A bash command for building a Tizen plugin explicitly from source:

```sh
USER_SRCS=`dirname $(which flutter-tizen)`/cache/artifacts/engine/common/cpp_client_wrapper/*.cc \
tizen build-native -C Release -a arm -c llvm-10.0 -r wearable-4.0-arm.flutter -e \
"-lflutter_tizen_wearable \
-std=c++17 \
-L`dirname $(which flutter-tizen)`/cache/artifacts/engine/tizen-arm-release \
-I`dirname $(which flutter-tizen)`/cache/artifacts/engine/common/cpp_client_wrapper/include \
-I`dirname $(which flutter-tizen)`/cache/artifacts/engine/common/public" \
-- [project directory containing project_def.prop]
```

- The `tizen` CLI executable must be on your PATH.
- The command can be customized as you need, for example:
  - `-a arm` can be replaced with `-a x86` (x86) or `-a aarch64` (arm64).
  - `-r wearable-4.0-arm` can be replaced with `-r wearable-4.0-x86` (x86) or `-r wearable-4.0-arm64` (arm64).
  - `tizen-arm-release` can be replaced with `tizen-x86-release` (x86) or `tizen-arm64-release` (arm64).
- The `-r` option should be omitted when building for Tizen 6.0 or above (e.g. `profile` is set to `common-6.0` in `project_def.prop`).
