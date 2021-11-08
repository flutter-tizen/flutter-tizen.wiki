## Unsupported features

- Running release/profile mode apps on x86 emulators. Apps can only run in debug mode on emulators.
- Caching [SkSL shaders](https://flutter.dev/docs/perf/rendering/shader). This issue is tracked by [flutter-tizen/engine#99](https://github.com/flutter-tizen/engine/issues/99).
- Accessibility features. This issue is tracked by [flutter-tizen/flutter-tizen#151](https://github.com/flutter-tizen/flutter-tizen/issues/151).
- Some system service functions:
  - `Clipboard`: `getData`, `setData` (only works within an app but not across different apps).
  - `SystemChrome`: `restoreSystemUIOverlays`, `setApplicationSwitcherDescription`, `setEnabledSystemUIMode`, `setSystemUIOverlayStyle`.
- Some platform configurations:
  - `platformBrightness` is always set to "light". This affects `MaterialApp.dartTheme`, `MediaQueryData.platformBrightness`, and others.
  - `textScaleFactor` is always set to 1.0.
- [Adding to an app](https://flutter.dev/docs/development/add-to-app).
- Building a multi-arch TPK.
- The `Platform.isTizen` property doesn't exist in `dart:io`'s `Platform` class. The following check can be used as a replacement.<p>
  ```dart
  bool isTizen = Platform.environment.containsKey('TIZEN_API_VERSION');
  ```

## Commands

- Partially supported
  - `screenshot`: The default screenshot type (`--type=device`) is not supported. See [Supported commands#screenshot](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/commands.md#screenshot).
- Unsupported
  - `assemble`, `attach`, `bash-completion`, `channel`, `daemon`, `downgrade`, `logs`, `upgrade`

## Plugins

- There's no Firebase-related plugins ([FlutterFire](https://firebase.flutter.dev)) support for Tizen devices. (You may create your own wrapper of the Firebase REST APIs.) This issue is tracked by [flutter-tizen/flutter-tizen#229](https://github.com/flutter-tizen/flutter-tizen/issues/229).
- Pure Dart plugins that are not based on platform channels (`path_provider_tizen`, `shared_preferences_tizen`, `url_launcher_tizen`) currently only operate properly on root (main) isolates. In order to use such plugins on secondary isolates, you must manually register the plugins by calling their `register()` functions (e.g. `PathProviderPlugin.register()`).
- Playback of DRM-protected content is not supported by `video_player_tizen`. This issue is tracked by [flutter-tizen/flutter-tizen#217](https://github.com/flutter-tizen/flutter-tizen/issues/217). There are also other minor [issues](https://github.com/flutter-tizen/plugins/issues/58) with the `video_player_tizen` plugin (e.g. not supporting TV emulators).

## General limitations

- Tizen devices are not supported by the official [Flutter extension](https://flutter.dev/docs/development/tools/vs-code) for VS Code. You can still [attach and debug your apps](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md) using the VS Code debugger and Flutter DevTools.
- The flutter-tizen tool depends on a specific (latest stable) version of the Flutter framework. A user cannot choose a framework version to build their app with.
- Tizen devices that are not listed in [#supported-devices](https://github.com/flutter-tizen/flutter-tizen#supported-devices) (e.g. Family Hub) are not officially supported.
- (Windows only) As noted in [Set up Tizen emulators](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/install-tizen-sdk.md#set-up-tizen-emulators), Tizen emulators cannot launch on AMD-based systems. You also need to disable Hyper-V to use Tizen emulators.

## TV limitations

- Flutter apps cannot be run on 2020 or earlier TV models (Tizen 5.5 or older) due to Samsung VD division's security policies. For more information, see [this comment](https://github.com/flutter-tizen/flutter-tizen/issues/199#issuecomment-906896886).
- For a similar reason, apps created with the `--tizen-language cpp` option cannot be run on TV devices.
- TV devices generally have more limitations than other types of devices. e.g. The following sdb commands are not supported by TV devices: `shell`, `dlog`, `push`, `pull`, `root`.

## Bugs & Unimplemented features

- [flutter-tizen/flutter-tizen#issues](https://github.com/flutter-tizen/flutter-tizen/issues)
- [flutter-tizen/engine#issues](https://github.com/flutter-tizen/engine/issues)
- [flutter-tizen/plugins#issues](https://github.com/flutter-tizen/plugins/issues)
