You don't typically need to build the Flutter engine or Tizen embedder locally from source. Pre-built [artifacts](https://github.com/flutter-tizen/engine/releases) are automatically downloaded when you build an app with the [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) tool.

You can find the Tizen embedder source code from the [flutter-tizen/engine](https://github.com/flutter-tizen/engine/tree/HEAD/shell/platform/tizen) repo. To learn how custom platform embedders work, see [A handbook for newcomers](https://github.com/flutter-tizen/flutter-tizen/wiki/A-handbook-for-newcomers#learning-resources).

## Setting up the build environment

- Follow steps 2-5 in [Setting up the Engine development environment](https://github.com/flutter/flutter/wiki/Setting-up-the-Engine-development-environment).
  - If you're using Ubuntu 20.04, install _python2_ first (`sudo apt install python`).
  - In step 4, use `"https://github.com/flutter/engine.git"` as the value of `"url"`.
- Fetch the latest engine source from [flutter-tizen/engine](https://github.com/flutter-tizen/engine)'s default branch. For example, if the current default branch is `flutter-2.10.1-tizen`,

  ```sh
  cd src/flutter
  git remote rename origin upstream
  git remote add origin https://github.com/flutter-tizen/engine.git
  git fetch origin
  git checkout flutter-2.10.1-tizen

  cd ..
  gclient sync -D
  ```

  Note: You must run `gclient sync` every time you switch the branch.

- Download [tizen_tools](https://github.com/flutter-tizen/tizen_tools) to the `src` directory.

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

Run the ninja build for your target architecture and build mode in the `src` directory.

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
--no-full-dart-sdk \
--no-build-embedder-examples \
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
--no-full-dart-sdk \
--no-build-embedder-examples \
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
--no-full-dart-sdk \
--no-build-embedder-examples \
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
--no-full-dart-sdk \
--no-build-embedder-examples \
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
--no-full-dart-sdk \
--no-build-embedder-examples \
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
--no-full-dart-sdk \
--no-build-embedder-examples \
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
--no-full-dart-sdk \
--no-build-embedder-examples \
--embedder-for-target \
--build-tizen-shell
ninja -C out/linux_debug_x86
```

</details>

The output binaries (`libflutter_*.so`) are generated in `out/linux_[mode]_[arch]`.

Tip: You can reduce the total build time by specifying a build target that you want to build. For example,

```sh
ninja -C out/linux_release_arm tizen
ninja -C out/linux_release_arm flutter_tizen_wearable
ninja -C out/linux_release_arm flutter_tizen_unittests
ninja -C out/linux_release_arm clang_x64/gen_snapshot
```

## Using local engines with the flutter-tizen tool

To test the engine you've just built, you need to replace the tool's cached artifacts with your own binaries (do not use the `--local-engine` option). For example, if your engine has been built for tizen-arm-release, you can use these commands:

```bash
FLUTTER_TIZEN=$(dirname $(dirname $(which flutter-tizen)))
cp out/linux_release_arm/libflutter_*.so $FLUTTER_TIZEN/flutter/bin/cache/artifacts/engine/tizen-arm-release

# Optional:
cp -r out/linux_release_arm/{cpp_client_wrapper,icu,public} $FLUTTER_TIZEN/flutter/bin/cache/artifacts/engine/tizen-common
```
