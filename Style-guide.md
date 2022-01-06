## Dart

Any Dart code in this repo should generally follow the [code style for the official Flutter repo](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo). You may also read the [Effective Dart](https://dart.dev/guides/language/effective-dart) guidelines which will help you write clean and consistent code.

If you're using Visual Studio Code, you can use the [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) extension to automatically format and analyze your code:
1. Install the Dart extension.
1. Run the `flutter-tizen` command at least once from the command line.
1. Add the root of this repo (which contains the [`analysis_options.yaml`](https://github.com/flutter-tizen/flutter-tizen/blob/master/analysis_options.yaml) file) to your workspace.
1. Enable **Format on Save** in the settings.

## C/C++

Any C/C++ code in the flutter-tizen repos should follow the [Google C++ style](https://google.github.io/styleguide/cppguide.html). To verify formatting of your code with clang-format, run:

```sh
$ sudo apt install clang-format-11
$ clang-format-11 -style=Google [source file]
```

If you're using Visual Studio Code, you can use the [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extension to automatically format your code:
1. Install the C/C++ extension.
1. Enable **Format on Save** in the settings.
1. (Linux/WSL-only) Set the default `clang-format` path in the settings (JSON):<p>
   ```json
   "C_Cpp.clang_format_path": "/usr/bin/clang-format-11",
   ```
