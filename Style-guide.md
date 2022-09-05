## Dart

Any Dart code in this project should follow [the Flutter repo's coding convention](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo). Also, it is highly recommended to read the [Dart style guide](https://dart.dev/guides/language/effective-dart) before you start writing code.

If you're using Visual Studio Code, you can use the [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) extension to automatically format and analyze your code:
1. Install the Dart extension.
1. Run the `flutter-tizen` command at least once from the command line.
1. Add the root of this repo (which contains the [`analysis_options.yaml`](https://github.com/flutter-tizen/flutter-tizen/blob/master/analysis_options.yaml) file) to your workspace.
1. Enable **Format on Save** in the settings.

## C/C++

Any C/C++ code in this project should follow [Google's C++ coding convention](https://google.github.io/styleguide/cppguide.html).

To verify formatting of your code with clang-format, install `clang-format-15` from https://apt.llvm.org and run:

```sh
$ clang-format-15 [source_file]
```

If you're using Visual Studio Code, you can use the [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extension to automatically format your code:
1. Install the C/C++ extension.
1. Enable **Format on Save** in the settings.
1. (Optional) If you don't want to use `clang-format` bundled with the extension, you can specify a path to `clang-format` in the extension settings:<p>
   ```json
   "C_Cpp.clang_format_path": "/usr/bin/clang-format-15",
   ```

You might also read:
- [Recommended settings for VS Code](https://github.com/flutter-tizen/flutter-tizen/wiki/Recommended-settings-for-VS-Code)
- [Use of `auto` in the embedder code](https://github.com/flutter-tizen/engine/pull/275)
- [Refactoring guide for the plugins repo](https://github.com/flutter-tizen/plugins/issues/354)
