## Dart

Any Dart code in this project should follow [the Flutter repo's coding convention](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo). It is also highly recommended to read the [Dart style guide](https://dart.dev/guides/language/effective-dart) before you start writing code.

If you're using Visual Studio Code, you can use the [**Dart**](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) extension to automatically format and analyze your code:
1. Install the **Dart** extension.
1. Run the `flutter-tizen` command at least once from the command line.
1. Add the root of this repo (which contains the [`analysis_options.yaml`](https://github.com/flutter-tizen/flutter-tizen/blob/master/analysis_options.yaml) file) to your workspace.
1. Enable **Format on Save** in the settings.

## C/C++

Any C/C++ code in this project should follow [Google's C++ style guide](https://google.github.io/styleguide/cppguide.html).

To verify the formatting of your code with clang-format, install `clang-format-16` from https://apt.llvm.org and run:

```sh
$ clang-format-16 [<file> ...]
```

If you're using Visual Studio Code, you can use the [**C/C++**](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) extension to format your code automatically:
1. Install the **C/C++** extension.
1. Enable **Format on Save** in the settings.
1. (Optional) If you don't want to use the extension's built-in `clang-format` executable, you can customize the `clang-format` path in the extension settings:<p>
   ```json
   "C_Cpp.clang_format_path": "/usr/bin/clang-format-16",
   ```

You might also read:
- [Recommended settings for VS Code](https://github.com/flutter-tizen/flutter-tizen/wiki/Recommended-settings-for-VS-Code)
- [Use of `auto` in the embedder code](https://github.com/flutter-tizen/engine/pull/275)
- [Refactoring guide for the plugins repo](https://github.com/flutter-tizen/plugins/issues/354)

## GN

Any GN file (`.gn`) in the [embedder](https://github.com/flutter-tizen/embedder) repo should follow [Google's GN style guide](https://gn.googlesource.com/gn/+/main/docs/style_guide.md).

After setting up the build environment by following the instructions in the repo's README, run the following command to format your GN file(s).

```sh
$ third_party/gn/gn format [<file> ...]
```

## Python

There's no strict rule for styling Python code in this project. However, we generally use the autopep8 formatter bundled with the [**Python**](https://marketplace.visualstudio.com/items?itemName=ms-python.python) extension of VS Code to format the Python code.

The default indent size of autopep8 is 4, so you need to add the following arguments to **Autopep8 Args** in the VS Code settings.

```json
"python.formatting.autopep8Args": [
  "--indent-size=2",
  "--ignore=E121"
],
```