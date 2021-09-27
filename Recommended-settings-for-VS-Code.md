## App developer

1. Install the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) and [**Flutter**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) extensions.
1. Enable **Format on Save** (`editor.formatOnSave`) in the VS Code settings.

## Plugin developer

1. Install the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) and [**C/C++**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extensions.
1. Create a plugin project and import to your workspace.
1. Open the VS Code settings by pressing `Ctrl`+`Shift`+`P` and selecting `Preferences: Open Settings (JSON)`.
1. Customize the [default settings](https://code.visualstudio.com/docs/cpp/customize-default-settings-cpp) of the C/C++ extension as follows:<p>
   ```json
   "C_Cpp.default.cppStandard": "c++17",
   "C_Cpp.default.includePath": [
       "${workspaceFolder}/**",
       "[SDK_PATH]/flutter/bin/cache/artifacts/engine/tizen-common/**",
       "${HOME}/tizen-studio/platforms/tizen-4.0/wearable/rootstraps/wearable-4.0-device.core/usr/include/**"
   ]
   ```
   - `"[SDK_PATH]/flutter/.../tizen-common/**"`: Contains the C++ client wrapper and public embedder headers. Replace `[SDK_PATH]` with your own path to the **flutter-tizen** installation directory.
   - `${HOME}/tizen-studio/.../include/**"`: Contains Tizen API headers. Change the value as necessary if `tizen-studio` has been installed to another location or if you want to use a different rootstrap.
1. To apply these values for each of your folders independently, press `Ctrl`+`Shift`+`P` and select `C/C++: Edit Configurations (JSON)` to open [`c_cpp_properties.json`](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference).

## Engine contributor

1. Install the [**C/C++**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extension.
1. [Compile the engine](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source#compiling-the-engine) for tizen-arm-release (or your favorite architecture and build mode) and make sure the `src/out/linux_release_arm/compile_commands.json` file has been generated.
1. Add the engine directory (`src/flutter`) to your workspace.
1. Press `Ctrl`+`Shift`+`P` and select `C/C++: Edit Configurations (JSON)` to open [`c_cpp_properties.json`](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference).
1. Configure properties in `configurations` as follows:<p>
   ```json
   "includePath": [
       "${default}",
       "${workspaceFolder}/shell/platform/common/public"
   ],
   "compileCommands": "${workspaceFolder}/../out/linux_release_arm/compile_commands.json",
   "cppStandard": "c++17",
   ...
   ```

If you've installed the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) extension, you might want to disable Dart language analysis of the engine directory:

1. Open the workspace settings.
1. Add the absolute path to the engine directory (e.g. `/home/.../engine/src/flutter`) to **Analysis Excluded Folders** (`dart.analysisExcludedFolders`).
