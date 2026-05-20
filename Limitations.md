## General

- The official [Flutter extension for VS Code](https://docs.flutter.dev/development/tools/vs-code) does not support Tizen devices. You can use [this workaround](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md) to debug your app using the VS Code debugger and Flutter DevTools.
- The flutter-tizen tool always depends on the latest stable version of the Flutter framework. You can use one of [these tags](https://github.com/flutter-tizen/flutter-tizen/tags) to depend on an older version of the framework.
- Tizen devices that are not listed in [#supported-devices](https://github.com/flutter-tizen/flutter-tizen#supported-devices) (e.g. Family Hub) are not officially supported.
- Building a multi-arch TPK is not supported.
- Dart-to-JavaScript (exporting to the web application format) is not supported. This issue is being tracked by [flutter-tizen#245](https://github.com/flutter-tizen/flutter-tizen/issues/245).
- [Hosting a native platform view](https://docs.flutter.dev/development/platform-integration/android/platform-views) (NUI or EFL widget) within a Flutter app is not currently supported. This issue is being tracked by [flutter-tizen#459](https://github.com/flutter-tizen/flutter-tizen/issues/459).
  - c.f. [Hosting a Flutter view](https://docs.flutter.dev/development/add-to-app) within a native platform view is already [supported](https://github.com/flutter-tizen/flutter-tizen/wiki/Adding-to-existing-app).
- [App state restoration](https://api.flutter.dev/flutter/services/RestorationManager-class.html) is not automatically done by the framework because the required functionality is [not available](https://github.com/flutter-tizen/embedder/issues/11#issuecomment-1345788084) on Tizen.
- The `platforms` field on assets in `pubspec.yaml` does not accept `tizen`; upstream rejects unknown values with a hard parse error. Use `platforms: [android]` to include an asset in the Tizen build (it shares the Android asset channel), or omit `platforms` to include it everywhere. There is no way to target Tizen exclusively.

## Plugins

- Not all Firebase plugins ([FlutterFire](https://firebase.flutter.dev)) are currently available for Tizen. This issue is being tracked by [flutter-tizen#353](https://github.com/flutter-tizen/flutter-tizen/issues/353).
- Some plugins may stop working after a hot restart in background (non-root) isolates. This issue is related to [flutter-tizen#516](https://github.com/flutter-tizen/flutter-tizen/pull/516).
- The webview plugin ([webview_flutter_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/webview_flutter)) is currently unstable and not recommended for production use.
- There have been several attempts to create a Flutter application for playing youtube video on TV, but all of them used webview_flutter_tizen. Currently, we do not provide a native embedded YouTube player. ([plugins/issues/517](https://github.com/flutter-tizen/plugins/issues/517), [plugins/issues/840](https://github.com/flutter-tizen/plugins/issues/840))

## APIs

- Some `SystemChrome` functions are not supported due to the platform limitations.
  - [`setApplicationSwitcherDescription`](https://api.flutter.dev/flutter/services/SystemChrome/setApplicationSwitcherDescription.html)
  - [`setEnabledSystemUIMode`](https://api.flutter.dev/flutter/services/SystemChrome/setEnabledSystemUIMode.html) ([partially supported](https://github.com/flutter-tizen/engine/pull/207))
  - [`setSystemUIOverlayStyle`](https://api.flutter.dev/flutter/services/SystemChrome/setSystemUIOverlayStyle.html)
- The [`platformBrightness`](https://api.flutter.dev/flutter/widgets/MediaQueryData/platformBrightness.html) property always returns `Brightness.light` since the platform doesn't support Dark mode.
- The `Platform.isTizen` property is not available from the [`dart:io`](https://api.flutter.dev/flutter/dart-io/dart-io-library.html) package. You may use the [`isTizen`](https://pub.dev/documentation/flutter_tizen/latest/flutter_tizen/isTizen.html) property from the [`flutter_tizen`](https://pub.dev/packages/flutter_tizen) package instead.
- Some [accessibility features](https://docs.flutter.dev/development/accessibility-and-localization/accessibility) may not be supported on certain devices. See [flutter-tizen#151](https://github.com/flutter-tizen/flutter-tizen/issues/151#issuecomment-1064857205) for details.
- Layout dimensions do not change when a software keyboard is shown. This issue is being tracked by [flutter-tizen#70](https://github.com/flutter-tizen/flutter-tizen/issues/70).
- Changing the appearance of the mouse cursor using [`SystemMouseCursors`](https://api.flutter.dev/flutter/services/SystemMouseCursors-class.html) is supported on TV devices only. Only the `basic`, `click`, `none`, and `text` types are supported.

## TV limitations

- Flutter apps cannot be run on 2020 or earlier TV models (Tizen 5.5 or earlier) due to Samsung TV division's security policies. More information can be found in [this comment](https://github.com/flutter-tizen/flutter-tizen/issues/199#issuecomment-906896886).
- For a similar reason, apps created with the `--tizen-language cpp` option cannot be run on TV devices.
- TV devices generally have more restrictions than other types of devices. For example, the following sdb commands are not supported by TV devices: `shell`, `dlog`, `push`, `pull`, `root`.
- Flutter-tizen does not provide support for the development of [Smart Signage](https://developer.samsung.com/smarttv/signage) applications.
While it is possible to create and test an application locally on certain devices, we do not provide support for technical issues, such as installation, debugging, and testing.
For more information on signage models, please refer to [Signage model groups](https://developer.samsung.com/smarttv/develop/specifications/signage-model-groups.html?device=signage).

## Performance

- [SkSL shader caching](https://docs.flutter.dev/perf/shader#how-to-use-sksl-warmup) is not supported. This feature has been [disabled](https://github.com/flutter-tizen/engine/issues/99) because it significantly increases the app startup latency.
- The Tizen embedder doesn't support the Vulkan rendering backend (only supports EGL and Evas GL). This issue is being tracked by [embedder#4](https://github.com/flutter-tizen/embedder/issues/4).
- [Impeller](https://github.com/flutter/flutter/wiki/Impeller) is not currently available for Tizen. This issue is being tracked by [embedder#15](https://github.com/flutter-tizen/embedder/issues/15).