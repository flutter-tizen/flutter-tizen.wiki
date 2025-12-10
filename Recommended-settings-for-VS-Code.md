## App developer

1. Install the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) and [**Flutter**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) extensions.
1. Enable **Format on Save** (`editor.formatOnSave`) in the VS Code settings.

## Plugin developer

1. Install the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) and [**C/C++**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extensions.
1. Open the VS Code settings (JSON) by pressing `Ctrl`+`Shift`+`P` and typing `Preferences: Open User Settings (JSON)`.
1. Customize the [default settings](https://code.visualstudio.com/docs/cpp/customize-default-settings-cpp) of the C/C++ extension as follows:<p>
   ```json
   "C_Cpp.default.cppStandard": "c++17",
   "C_Cpp.default.includePath": [
       "${workspaceFolder}/**",
       "[SDK_PATH]/flutter/bin/cache/artifacts/engine/tizen-common/**",
       "[SDK_PATH]/flutter/bin/cache/dart-sdk/include/**",
       "${HOME}/.tizen-extension-platform/server/sdktools/data/platforms/tizen-6.0/iot-headed/rootstraps/iot-headed-6.0-device.core/usr/include/**",
   ]
   ```
   - `"[SDK_PATH]/flutter/.../**"`: Contains common engine and embedder headers. Replace `[SDK_PATH]` with your own path to the **flutter-tizen** installation directory.
   - `${HOME}/.tizen-extension-platform/.../**"`: Contains Tizen API headers. You can adjust the path as necessary if `Tizen SDK` is installed in a different location or if you want to use a different rootstrap.
1. Alternatively, if you want to customize the settings of individual folders in the workspace, press `Ctrl`+`Shift`+`P` and type `C/C++: Edit Configurations (JSON)` to open [`c_cpp_properties.json`](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference).

## Embedder developer

1. Install the [**C/C++**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extension.
1. Compile the [embedder](https://github.com/flutter-tizen/embedder) for arm and make sure the `src/out/tizen_arm/compile_commands.json` file has been generated.
1. Add the root folder (`embedder`) to the workspace.
1. Press `Ctrl`+`Shift`+`P` and type `C/C++: Edit Configurations (JSON)` to open [`c_cpp_properties.json`](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference).
1. Configure the properties in the JSON file as follows:<p>
   ```json
   "includePath": [
     "${workspaceFolder}/src",
     "${workspaceFolder}/src/flutter/shell/platform/common/public"
   ],
   "compileCommands": "${workspaceFolder}/src/out/tizen_arm/compile_commands.json",
   "cppStandard": "c++17",
   ```
1. To disable code analysis for third-party dependencies and sysroot files, open the VS Code settings (JSON) and add the following properties.<p>
   ```json
   "C_Cpp.files.exclude": {
     "/usr/include/**": true,
     "**/embedder/src/third_party/**": true,
     "**/embedder/src/sysroot/**": true
   },
   ```