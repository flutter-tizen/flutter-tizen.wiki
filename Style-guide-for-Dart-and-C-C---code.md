## Dart

Any Dart code in this repo should generally follow the [style guide for the official Flutter repo](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo). You may also read the [Effective Dart](https://dart.dev/guides/language/effective-dart) guidelines which will help you write clean and consistent code.

If you're using Visual Studio Code, first install the [Dart extension](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) (by the Dart team), and add the root of this repo (which contains the [`analysis_options.yaml`](https://github.com/flutter-tizen/flutter-tizen/blob/master/analysis_options.yaml) file) to your workspace after running the `flutter-tizen` command at least once from the command line.

## C/C++

Any C/C++ code in the [flutter-tizen/engine](https://github.com/flutter-tizen/engine) or [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repo must follow the [Google C++ style guide](https://google.github.io/styleguide/cppguide.html).

To verify formatting of your code using clang-format, run this:

```sh
$ sudo apt install clang-format-11
$ clang-format-11 -style=Google -i [source file]
```

If you're using Visual Studio Code, first install the [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) (by Microsoft), and then follow these steps:

1. Open the Workspace Settings (press `Ctrl`+`Shift`+`P` and select `Preferences: Open Workspace Settings (JSON)`).
2. Add this line to the end of `"settings"`:<p>
   ```
   "C_Cpp.clang_format_fallbackStyle": "Google",
   ```
3. (Linux/WSL-only) Install `clang-format-11`, and add this line to the end of `"settings"`:<p>
   ```
   "C_Cpp.clang_format_path": "/usr/bin/clang-format-11",
   ```