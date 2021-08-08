## App developer

1. Install the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) and [**Flutter**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) extensions.
1. Enable **Format on Save** (`editor.formatOnSave`) in the settings.

## Plugin developer

1. Install the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) and [**C/C++**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extensions.
1. Create a plugin project and import to your workspace.
1. Press `Ctrl`+`Shift`+`P` and select `C/C++: Edit Configurations (JSON)` to open [`c_cpp_properties.json`](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference) of the project.
1. Configure `includePath` as follows.<p>
   ```json
   "includePath": [
     "${workspaceFolder}/tizen/**",
     "[SDK_PATH]/flutter/bin/cache/artifacts/engine/tizen-common/**",
     "${HOME}/tizen-studio/platforms/tizen-4.0/wearable/rootstraps/wearable-4.0-device.core/usr/include/**"
   ],
   ```
   - `"${workspaceFolder}/tizen/**"`: Contains the plugin's C++ source code.
   - `"[SDK_PATH]/flutter/.../tizen-common/**"`: Contains the C++ client wrapper and public embedder headers. Replace `[SDK_PATH]` with your own path to the **flutter-tizen** installation directory.
   - `${HOME}/tizen-studio/.../include/**"`: Contains Tizen API headers. Change the value as necessary if `tizen-studio` has been installed to another location or if you want to use a different rootstrap.
1. Set the value of `cppStandard` to `c++17`.<p>
   ```json
   "cppStandard": "c++17",
   ```
1. Remove `configurationProvider` or `compileCommands` if present.

## Engine contributor

1. Install the [**C/C++**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extension.
1. [Run the `gn` command](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source#compiling-the-engine) at least once and make sure the `src/out/compile_commands.json` file has been generated.
1. Add the engine directory (`src/flutter`) to your workspace.
1. Press `Ctrl`+`Shift`+`P` and select `C/C++: Edit Configurations (JSON)` to open [`c_cpp_properties.json`](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference).
1. Configure `includePath` as follows.<p>
   ```json
   "includePath": [
     "${default}",
     "${workspaceFolder}/shell/platform/common/public"
   ],
   ```
1. Configure `compileCommands` as follows (create if not present).<p>
   ```json
   "compileCommands": "${workspaceFolder}/../out/compile_commands.json",
   ```
1. Set the value of `cppStandard` to `c++17`.<p>
   ```json
   "cppStandard": "c++17",
   ```

If you've installed the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) extension, you might want to disable the Dart language analysis of the engine directory:

1. Open the workspace settings.
1. Add the absolute path to the engine directory (e.g. `/home/.../engine/src/flutter`) to **Analysis Excluded Folders** (`dart.analysisExcludedFolders`).
