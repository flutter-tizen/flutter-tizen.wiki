## Getting the latest engine/embedder

Pre-built engine and embedder artifacts are automatically released on https://github.com/flutter-tizen/engine/releases after a new engine commit is merged. These beta releases are untested and unstable, and may have bugs or incompatible API changes. To download one of the beta releases,

1. Open the `bin/internal/engine.version` file of your flutter-tizen installation.
1. Overwrite the file with the corresponding commit hash in https://github.com/flutter-tizen/engine/releases.
1. Done. Build your app with the `flutter-tizen build tpk` or `flutter-tizen run` command.

Note: The artifacts are downloaded to the `flutter/bin/cache/artifacts/engine` directory of your flutter-tizen installation.

If you want to test a PR that hasn't even been merged yet, follow these steps:

1. Download and install [**GitHub CLI**](https://cli.github.com/manual/installation) if it's not installed. If you're using GitHub CLI for the first time, make sure to log in by typing `gh auth login`.
1. Go to the **Checks** tab of your target PR and click the job name (**Build**) from the left sidebar.
1. Find the **Run ID** from the URL of the Summary page. For example, if the URL is as follows, the Run ID is `1590418014`.<p>
   ```
   https://github.com/flutter-tizen/engine/actions/runs/1590418014
   ```
1. Run the following command(s) to download build artifacts. Replace `[RUN_ID]` with the Run ID you found in the previous step.<p>
   ```sh
   # Linux/macOS (Bash/Zsh)
   TIZEN_ENGINE_GITHUB_RUN_ID=[RUN_ID] flutter-tizen precache --tizen --force

   # Windows (PowerShell)
   $env:TIZEN_ENGINE_GITHUB_RUN_ID = [RUN_ID]
   flutter-tizen precache --tizen --force
   $env:TIZEN_ENGINE_GITHUB_RUN_ID = ''
   ```
1. Done. Build your app with the `flutter-tizen build tpk` or `flutter-tizen run` command.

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
