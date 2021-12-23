## Getting the latest engine/embedder

Pre-built engine and embedder artifacts are typically released every 2-5 weeks on https://github.com/flutter-tizen/engine/releases. If you want to test a new feature that hasn't been released, you can manually download the corresponding beta build from the CI as follows. Beware that beta builds are untested and unstable, and may have bugs or incompatible API changes.

1. Download and install [GitHub CLI](https://cli.github.com/manual/installation) if it's not installed. After installing, make sure to log in by typing `gh auth login`.

1. Find your target commit from [flutter-tizen/engine's commit list](https://github.com/flutter-tizen/engine/commits), click the green check mark (✔️) on it, and click **Details**.

   ![](https://user-images.githubusercontent.com/40190588/146716997-01346710-a202-4ed4-b08d-1f5c03f25cb3.png)

1. Find the **Run ID** from the **URL** of the **Summary** page.

   ![](https://user-images.githubusercontent.com/40190588/146716790-d060e4c9-0602-4eec-8d70-5439d22048d5.png)

   For example, if the URL is as follows, the Run ID is `1590418014`.

   ```
   https://github.com/flutter-tizen/engine/actions/runs/1590418014
   ```

1. Run the following command(s) to download build artifacts. Replace `[RUN_ID]` with the Run ID you found in the previous step.

   ```sh
   # Linux/macOS (Bash/Zsh)
   TIZEN_ENGINE_GITHUB_RUN_ID=[RUN_ID] flutter-tizen precache --tizen --force

   # Windows (PowerShell)
   $env:TIZEN_ENGINE_GITHUB_RUN_ID = [RUN_ID]
   flutter-tizen precache --tizen --force
   $env:TIZEN_ENGINE_GITHUB_RUN_ID = ''
   ```

   The artifacts will be downloaded to the `flutter-tizen/flutter/bin/cache/artifacts/engine` directory.

1. Done. You can now build your app with the `flutter-tizen run` command.

## Running flutter-tizen on WSL (Windows Subsystem for Linux)

Note: Use WSL1 if you want to use Tizen emulators or your Tizen device is connected via USB, since WSL2 doesn't support USB pass-through.

1. (Windows) Install [Tizen Studio](https://developer.tizen.org/development/tizen-studio/download) using the GUI installer. Also install emulator packages using _Package Manager_ if you need.

1. (Linux) Install Tizen Studio using the CLI installer. On Ubuntu 20.04, for example:

   ```sh
   # Install dependencies.
   sudo apt update
   sudo apt install wget pciutils zip libncurses5 python libpython2.7

   # Download and install Tizen Studio.
   wget http://download.tizen.org/sdk/Installer/tizen-studio_4.5/web-cli_Tizen_Studio_4.5_ubuntu-64.bin
   chmod a+x web-cli_Tizen_Studio_4.5_ubuntu-64.bin
   ./web-cli_Tizen_Studio_4.5_ubuntu-64.bin --accept-license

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

Moved to https://github.com/flutter-tizen/flutter-tizen/wiki/Debugging-and-profiling-the-engine.