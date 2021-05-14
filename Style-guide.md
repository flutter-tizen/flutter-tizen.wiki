## Dart

Any Dart code in this repo should generally follow the [style guide for the official Flutter repo](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo). You may also read the [Effective Dart](https://dart.dev/guides/language/effective-dart) guidelines which will help you write clean and consistent code.

If you're using Visual Studio Code, you can use the [Dart extension](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) to automatically format and analyze your code:
1. Install the Dart extension.
1. Run the `flutter-tizen` command at least once from the command line.
1. Add the root of this repo (which contains the [`analysis_options.yaml`](https://github.com/flutter-tizen/flutter-tizen/blob/master/analysis_options.yaml) file) to your workspace.
1. Enable the "Format on Save" option in the settings.

## C/C++

Any C/C++ code in the [flutter-tizen/engine](https://github.com/flutter-tizen/engine) or [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repo must follow the [Google C++ style guide](https://google.github.io/styleguide/cppguide.html).

To verify formatting of your code using clang-format, run this:

```sh
$ sudo apt install clang-format-11
$ clang-format-11 -style=Google -i [source file]
```

If you're using Visual Studio Code, you can use the [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) to automatically format your code:
1. Install the C/C++ extension.
1. Enable the "Format on Save" option in the settings.
1. (Linux/WSL-only) Install `clang-format-11`:<p>
   ```sh
   sudo apt update
   sudo apt install clang-format-11
   ```
   Open the workspace settings (press `Ctrl`+`Shift`+`P` and select `Preferences: Open Workspace Settings (JSON)`) and add this line to `"settings"`:<p>
   ```yaml
   "C_Cpp.clang_format_path": "/usr/bin/clang-format-11",
   ```
1. (Optional) Open the workspace settings and add this line to `"settings"`:<p>
   ```yaml
   "C_Cpp.clang_format_fallbackStyle": "Google",
   ```