## Unsupported features

- IDE extension support. Tizen devices are not supported by the official [Flutter extension](https://flutter.dev/docs/development/tools/vs-code) for VS Code. This issue is tracked by [flutter-tizen/flutter-tizen#88](https://github.com/flutter-tizen/flutter-tizen/issues/88).
- Dart bindings for Tizen native APIs. You need to use either [plugins](https://github.com/flutter-tizen/plugins) (recommended) or [Dart FFI](https://flutter.dev/docs/development/platform-integration/c-interop) to access underlying platform APIs. You can request a new plugin in [flutter-tizen/plugins#issues](https://github.com/flutter-tizen/plugins/issues) or create [by your own](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/develop-plugin.md).
  - Note: The [tizen_interop](https://github.com/flutter-tizen/tizen_interop) package is currently under development. (Needs documentation.)
- Running release/profile mode apps on Tizen x86 emulators. Apps can only run in debug mode on emulators.
- Caching [SkSL shaders](https://flutter.dev/docs/perf/rendering/shader). This issue is tracked by [flutter-tizen/engine#99](https://github.com/flutter-tizen/engine/issues/99).
- Taking screenshots (`flutter-tizen screenshot`) with the `--type=device` (default) option. Only the `rasterizer` type option is supported (see [Supported commands#screenshot](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/commands.md#screenshot)).
- Attaching to an already running app. `flutter-tizen attach` must be run **before** an app is launched.
- Accessibility features. This issue is tracked by [flutter-tizen/flutter-tizen#151](https://github.com/flutter-tizen/flutter-tizen/issues/151).
- Some system service functions:
  - `Clipboard`: `getData`, `setData` (only works within an app but not across different apps).
  - `SystemChrome`: `restoreSystemUIOverlays`, `setApplicationSwitcherDescription`, `setEnabledSystemUIOverlays`, `setSystemUIOverlayStyle`.
- Some platform configurations:
  - `platformBrightness` is always set to "light". This affects `MaterialApp.dartTheme`, `MediaQueryData.platformBrightness`, and others.
  - `textScaleFactor` is always set to 1.0.
- [Adding to an app](https://flutter.dev/docs/development/add-to-app).
- Building a multi-arch TPK.
- The `Platform.isTizen` property doesn't exist in the `Platform` class. The following check can be used as a workaround.<p>
  ```dart
  bool isTizen = Platform.environment.containsKey('TIZEN_API_VERSION');
  ```

## Plugins

- There's no firebase plugins ([FlutterFire](https://firebase.flutter.dev)) support for Tizen. You have to create your own wrapper of Firebase REST APIs (we haven't tested).
- Pure Dart plugins that are not based on platform channels (`path_provider_tizen`, `shared_preferences_tizen`, `url_launcher_tizen`) currently only operate properly on root (main) isolates. In order to use such plugins on secondary isolates, you must manually register the plugins by calling their `register()` functions (e.g. `PathProviderPlugin.register()`).

## General limitations

- The path to the flutter-tizen directory should not contain any **spaces**. Otherwise you will [not be able](https://github.com/flutter-tizen/plugins/issues/104) to build plugins or C++ app projects.
- The flutter-tizen tool depends on a specific (latest stable) version of the Flutter framework. A user cannot choose a framework version to build their app with.
- Some CLI commands available in the official Flutter SDK are not supported by flutter-tizen: `assemble`, `bash-completion`, `channel`, `daemon`, `downgrade`, `upgrade`.
- Tizen devices that are not listed in [README#supported-devices](https://github.com/flutter-tizen/flutter-tizen#supported-devices) (e.g. Family Hub) are not supported.
- When you create an app project with the `flutter-tizen create` command, `tizen` is automatically added as a target platform (`--platforms=tizen`) and it cannot be excluded explicitly.
- (Windows only) As noted in [Set up Tizen emulators](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/install-tizen-sdk.md#set-up-tizen-emulators), Tizen emulators are not supported on AMD-based systems. You also need to disable Hyper-V to use Tizen emulators.

## TV limitations

- Flutter apps cannot be run on 2020 or earlier TV models (Tizen 5.5 or older) due to security policies. In order to alleviate this limitation, you need to contact Samsung Electronics' VD division and make a contract to get your app package signed with a trusted certificate.
- An app created with the `--tizen-language cpp` option cannot be run on TV devices due to security policies.
- TV devices generally have more limitations than other types of devices. These sdb commands are not supported by TV devices: `shell`, `dlog`, `push`, `pull`, `root`.

## Bugs & Unimplemented features

- [flutter-tizen/flutter-tizen#issues](https://github.com/flutter-tizen/flutter-tizen/issues)
- [flutter-tizen/engine#issues](https://github.com/flutter-tizen/engine/issues)
- [flutter-tizen/plugins#issues](https://github.com/flutter-tizen/plugins/issues)
