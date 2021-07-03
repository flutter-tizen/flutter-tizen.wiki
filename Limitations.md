## Unsupported features

- IDE extension support. Tizen devices are not supported by the official [Flutter extension](https://flutter.dev/docs/development/tools/vs-code) for VS Code. This issue is tracked by [flutter-tizen/flutter-tizen#88](https://github.com/flutter-tizen/flutter-tizen/issues/88).
- Dart bindings for Tizen native APIs. You need to use either [plugins](https://github.com/flutter-tizen/plugins) (recommended) or [Dart FFI](https://flutter.dev/docs/development/platform-integration/c-interop) to access underlying platform APIs. You can also request a new plugin in [flutter-tizen/plugins#issues](https://github.com/flutter-tizen/plugins/issues) or create [by your own](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/develop-plugin.md).
- Caching [SkSL shaders](https://flutter.dev/docs/perf/rendering/shader). This issue is tracked by [flutter-tizen/engine#99](https://github.com/flutter-tizen/engine/issues/99).
- Taking screenshots (`flutter-tizen screenshot`) with the `--type=device` (default) option. Only the `rasterizer` type option is supported (see [Supported commands#screenshot](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/commands.md#screenshot)).
- Attaching to an already running app. `flutter-tizen attach` must be run **before** an app is launched.
- Accessibility features. This issue is tracked by [flutter-tizen/flutter-tizen#151](https://github.com/flutter-tizen/flutter-tizen/issues/151).

## General limitations

- The flutter-tizen tool depends on a specific (latest stable) version of the Flutter framework. A user cannot choose a framework version to build their app with.
- Some CLI commands available from the official Flutter SDK are not supported by flutter-tizen: `assemble`, `bash-completion`, `channel`, `downgrade`, `upgrade`.
- When you create an app project with the `flutter-tizen create` command, `tizen` is automatically added as a target platform (`--platforms=tizen`) and it cannot be excluded explicitly.

## TV limitations

- Flutter apps cannot be run on 2020 or earlier TV models (Tizen 5.5 or older) due to security policies.
- A native type app created with the `--tizen-language cpp` option cannot be run on TV devices due to security policies.
- TV devices generally have more limitations than other types of devices. These sdb commands are not supported by TV devices: `shell`, `dlog`, `push`, `pull`, `root`.

## Bugs

- [flutter-tizen/flutter-tizen#issues](https://github.com/flutter-tizen/flutter-tizen/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [flutter-tizen/engine#issues](https://github.com/flutter-tizen/engine/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [flutter-tizen/plugins#issues](https://github.com/flutter-tizen/plugins/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
