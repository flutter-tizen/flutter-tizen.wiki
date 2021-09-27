You don't typically need to build a Flutter engine locally from source. Pre-built [engine binaries](https://github.com/flutter-tizen/engine/releases) are automatically downloaded when you build an app with the [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) tool.

You can find the Tizen embedder source code in [flutter-tizen/engine](https://github.com/flutter-tizen/engine)'s `shell/platform/tizen` directory. For basic information on custom platform embedders, see [Platform embedding](https://flutter.dev/docs/resources/architectural-overview#platform-embedding).

## Setting up the development environment

- Follow steps 2-5 in [Setting up the Engine development environment](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment).
  - If you're using Ubuntu 20.04, install _python2_ first (`sudo apt install python`).
  - In step 4, use `"https://github.com/flutter/engine.git"` as the value of `"url"`.
- Run `sudo apt install pkg-config libfreetype6-dev` to install dependent packages.
- Fetch the latest engine source from [flutter-tizen/engine](https://github.com/flutter-tizen/engine)'s default branch. For example, if the current default branch is `flutter-2.5.1-tizen`,

  ```sh
  cd src/flutter
  git remote rename origin upstream
  git remote add origin https://github.com/flutter-tizen/engine.git
  git fetch origin
  git checkout flutter-2.5.1-tizen

  cd ..
  gclient sync -D
  ```

  Note: You should run `gclient sync` every time you switch HEAD.

- Install [tizen_tools](https://github.com/flutter-tizen/tizen_tools) in the `src` directory.

  ```sh
  git clone https://github.com/flutter-tizen/tizen_tools.git
  cd tizen_tools
  ```

  Then, follow the instructions in [README](https://github.com/flutter-tizen/tizen_tools) to set up the toolchain.

- Disable unsupported compiler flags.

  ```patch
  --- a/build/config/compiler/BUILD.gn
  +++ b/build/config/compiler/BUILD.gn
  @@ -617,17 +617,13 @@ if (is_win) {

    if (!use_xcode) {
      default_warning_flags += [
  -      "-Wno-unused-but-set-parameter",
  -      "-Wno-unused-but-set-variable",
        "-Wno-implicit-int-float-conversion",
        "-Wno-c99-designator",
        "-Wno-deprecated-copy",
        # Needed for compiling Skia with clang-12
  -      "-Wno-psabi",
      ]
      if (!is_fuchsia) {
        default_warning_flags += [
  -        "-Wno-non-c-typedef-for-linkage",
          "-Wno-range-loop-construct",
        ]
      }
  ```

## Compiling the engine

Run ninja build for your target arch and build mode in the `src` directory.

<details>
<summary><b>tizen-arm-release</b></summary><p>

```sh
flutter/tools/gn \
--target-os linux \
--linux-cpu arm \
--no-goma \
--target-toolchain `pwd`/tizen_tools/toolchains \
--target-sysroot `pwd`/tizen_tools/sysroot/arm \
--target-triple armv7l-tizen-linux-gnueabi \
--runtime-mode release \
--enable-fontconfig \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_release_arm
```

</details>
<details>
<summary><b>tizen-arm-profile</b></summary><p>

```sh
flutter/tools/gn \
--target-os linux \
--linux-cpu arm \
--no-goma \
--target-toolchain `pwd`/tizen_tools/toolchains \
--target-sysroot `pwd`/tizen_tools/sysroot/arm \
--target-triple armv7l-tizen-linux-gnueabi \
--runtime-mode profile \
--enable-fontconfig \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_profile_arm
```

</details>
<details>
<summary><b>tizen-arm-debug</b></summary><p>

```sh
flutter/tools/gn \
--target-os linux \
--linux-cpu arm \
--no-goma \
--target-toolchain `pwd`/tizen_tools/toolchains \
--target-sysroot `pwd`/tizen_tools/sysroot/arm \
--target-triple armv7l-tizen-linux-gnueabi \
--runtime-mode debug \
--enable-fontconfig \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_debug_arm
```

</details>
<details>
<summary><b>tizen-arm64-release</b></summary><p>

```sh
flutter/tools/gn \
--target-os linux \
--linux-cpu arm64 \
--no-goma \
--target-toolchain `pwd`/tizen_tools/toolchains \
--target-sysroot `pwd`/tizen_tools/sysroot/arm64 \
--target-triple aarch64-tizen-linux-gnu \
--runtime-mode release \
--enable-fontconfig \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_release_arm64
```

</details>
<details>
<summary><b>tizen-arm64-profile</b></summary><p>

```sh
flutter/tools/gn \
--target-os linux \
--linux-cpu arm64 \
--no-goma \
--target-toolchain `pwd`/tizen_tools/toolchains \
--target-sysroot `pwd`/tizen_tools/sysroot/arm64 \
--target-triple aarch64-tizen-linux-gnu \
--runtime-mode profile \
--enable-fontconfig \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_profile_arm64
```

</details>
<details>
<summary><b>tizen-arm64-debug</b></summary><p>

```sh
flutter/tools/gn \
--target-os linux \
--linux-cpu arm64 \
--no-goma \
--target-toolchain `pwd`/tizen_tools/toolchains \
--target-sysroot `pwd`/tizen_tools/sysroot/arm64 \
--target-triple aarch64-tizen-linux-gnu \
--runtime-mode debug \
--enable-fontconfig \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_debug_arm64
```

</details>
<details>
<summary><b>tizen-x86-debug</b> (emulator)</summary><p>

```sh
flutter/tools/gn \
--target-os linux \
--linux-cpu x86 \
--no-goma \
--target-toolchain `pwd`/tizen_tools/toolchains \
--target-sysroot `pwd`/tizen_tools/sysroot/x86 \
--target-triple i586-tizen-linux-gnueabi \
--runtime-mode debug \
--enable-fontconfig \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_debug_x86
```

</details>

The compiled binaries (`libflutter_*.so`) are generated in `out/linux_[mode]_[arch]`.

Note: If you want to see detailed stack traces when profiling the engine ([flutter-tizen/engine#95](https://github.com/flutter-tizen/engine/issues/95)), enable the `enable_profiling` flag by applying [this patch](https://github.com/flutter-tizen/engine/commit/1c0b087169790d30c0bdde1e62f8effb852fbbd5).

## Troubleshooting

- You can safely ignore the GN warning regarding the `dart_platform_sdk` option.

  ```
  WARNING at build arg file (use "gn args <out_dir>" to edit):13:21: Build argument has no effect.
  dart_platform_sdk = true
                      ^---
  The variable "dart_platform_sdk" was set as a build argument
  but never appeared in a declare_args() block in any buildfile.

  To view all possible args, run "gn args --list <out_dir>"

  The build continued as if that argument was unspecified.
  ```

- If the build tool complains about missing _freetype2_ dependency, make sure you have installed `pkg-config` on your host, and set the environment variable as follows:

  ```bash
  export PKG_CONFIG_PATH=/usr/lib/x86_64-linux-gnu/pkgconfig
  ```

- If you see any build error, run `gclient sync` to ensure all dependencies are properly updated and try again.

## Using local engines with the flutter-tizen tool

To test the engine you've just built, you need to replace the tool's cached artifacts with your own binaries (do not use the `--local-engine` option). For example, if your engine has been built for tizen-arm-release, you can use these commands:

```bash
FLUTTER_TIZEN=$(dirname $(dirname $(which flutter-tizen)))
cp out/linux_release_arm/libflutter_*.so $FLUTTER_TIZEN/flutter/bin/cache/artifacts/engine/tizen-arm-release

# Optional:
cp -r out/linux_release_arm/{cpp_client_wrapper,icu,public} $FLUTTER_TIZEN/flutter/bin/cache/artifacts/engine/tizen-common
```

## Building the Linux desktop shell (experimental)

Prerequisite: [EFL built from source](https://www.enlightenment.org/docs/distros/ubuntu-start.md#Installing_from_Git).

```sh
# Revert the change you made to build/config/compiler/BUILD.gn in the above.
git stash -- build/config/compiler/BUILD.gn

# Build the engine for the current host (Linux x64) in debug mode.
flutter/tools/gn \
--no-goma \
--runtime-mode debug \
--enable-fontconfig \
--build-tizen-shell
ninja -C out/host_debug

# The executable file is generated in the output directory.
out/host_debug/flutter_tizen_shell --width=600 --height=800 --tpkroot=APP_PATH
```

- `APP_PATH` must contain `res/flutter_assets` and `res/icudtl.dat`.
- `flutter_assets` can be generated with the command `flutter build bundle`.
