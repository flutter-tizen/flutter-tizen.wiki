## Limited or unsupported features

- Running release/profile mode apps on x86 emulators. Apps can only run in debug mode on emulators.
- Caching [SkSL shaders](https://flutter.dev/docs/perf/rendering/shader). This issue is being tracked by [flutter-tizen/engine#99](https://github.com/flutter-tizen/engine/issues/99).
- Some [accessibility features](https://docs.flutter.dev/development/accessibility-and-localization/accessibility). See [flutter-tizen/flutter-tizen#151](https://github.com/flutter-tizen/flutter-tizen/issues/151#issuecomment-1064857205) for details.
- Some system service functions:
  - `Clipboard`: `getData`, `setData`, `hasStrings` (only works within an app but not across different apps).
  - `SystemChrome`: `setApplicationSwitcherDescription`, `setSystemUIOverlayStyle`.
- Dark theme ([`platformBrightness`](https://api.flutter.dev/flutter/widgets/MediaQueryData/platformBrightness.html)) - not supported by the platform.
- [Adding to an app](https://flutter.dev/docs/development/add-to-app). This issue is being tracked by [flutter-tizen/flutter-tizen#325](https://github.com/flutter-tizen/flutter-tizen/issues/325).
- Building a multi-arch TPK.
- Exporting the app package to `.wgt` (web application) format. This issue is being tracked by [flutter-tizen/flutter-tizen#245](https://github.com/flutter-tizen/flutter-tizen/issues/245).
- The `Platform.isTizen` property is not available from the `dart:io` library. The following check can be used as a workaround.<p>
  ```dart
  bool isTizen = Platform.environment.containsKey('TIZEN_API_VERSION');
  ```

## Plugins

- Firebase-related plugins ([FlutterFire](https://firebase.flutter.dev)) are not currently available for Tizen devices. This issue is being tracked by [flutter-tizen/flutter-tizen#229](https://github.com/flutter-tizen/flutter-tizen/issues/229). You may use the Firebase REST APIs directly or take a look at the [FlutterFire Dart SDK](https://invertase.io/blog/announcing-flutterfire-desktop) preview.
- Pure Dart plugins (`path_provider_tizen`, `shared_preferences_tizen`, `url_launcher_tizen`) currently only operate properly on root isolates. In order to use such plugins on non-root isolates, register the plugins by explicitly calling their `register` functions (e.g. `PathProviderPlugin.register`).
- The [`video_player_tizen`](https://github.com/flutter-tizen/plugins/tree/master/packages/video_player) plugin doesn't currently support playback of **DRM-protected** contents. This issue is being tracked by [flutter-tizen/flutter-tizen#217](https://github.com/flutter-tizen/flutter-tizen/issues/217).

## General limitations

- Tizen devices are not supported by the official [Flutter extension](https://flutter.dev/docs/development/tools/vs-code) for VS Code. You can still [attach and debug your apps](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md) using the VS Code debugger and Flutter DevTools.
- The flutter-tizen tool targets a single (latest stable) version of the Flutter framework. You can use [tags](https://github.com/flutter-tizen/flutter-tizen/tags) to depend on a specific version of the framework but note that we don't backport new features and bug patches to old releases.
- Tizen devices that are not listed in [#supported-devices](https://github.com/flutter-tizen/flutter-tizen#supported-devices) (e.g. Family Hub) are not officially supported.
- (Windows only) As noted in [Set up Tizen emulators](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/install-tizen-sdk.md#set-up-tizen-emulators), Tizen emulators cannot launch on AMD-based systems. You also need to disable Hyper-V to use Tizen emulators on Windows.

## TV limitations

- Flutter apps cannot be run on 2020 or earlier TV models (Tizen 5.5 or older) due to Samsung TV division's security policies. For more information, see [this comment](https://github.com/flutter-tizen/flutter-tizen/issues/199#issuecomment-906896886).
- For a similar reason, apps created with the `--tizen-language cpp` option cannot be run on TV devices.
- TV devices generally have more limitations than other types of devices. e.g. The following sdb commands are not supported by TV devices: `shell`, `dlog`, `push`, `pull`, `root`.
