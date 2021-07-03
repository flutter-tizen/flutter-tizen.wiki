## Unsupported features

- Caching [SkSL shaders](https://flutter.dev/docs/perf/rendering/shader). This issue is being tracked by [flutter-tizen/engine#99](https://github.com/flutter-tizen/engine/issues/99).
- The `flutter-tizen screenshot` command with the `--type=device` (default) option. Only the `rasterizer` type option is supported.
- Attaching to an already running app. `flutter-tizen attach` must be run **before** an app is launched.

## General limitations

- The flutter-tizen tool depends on a specific (latest stable) version of the Flutter framework. The user cannot choose a framework version to build their app with.

## Bugs

- [flutter-tizen/flutter-tizen#issues](https://github.com/flutter-tizen/flutter-tizen/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [flutter-tizen/engine#issues](https://github.com/flutter-tizen/engine/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [flutter-tizen/plugins#issues](https://github.com/flutter-tizen/plugins/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
