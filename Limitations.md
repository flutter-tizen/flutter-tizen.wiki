## General

- The official [Flutter extension for VS Code](https://docs.flutter.dev/development/tools/vs-code) does not support Tizen devices. You can use [this workaround](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md) to debug your app using the VS Code debugger and Flutter DevTools.
- The flutter-tizen tool always depends on the latest stable version of the Flutter framework. You can use one of [these tags](https://github.com/flutter-tizen/flutter-tizen/tags) to depend on an old version of the framework.
- Tizen devices that are not listed in [#supported-devices](https://github.com/flutter-tizen/flutter-tizen#supported-devices) (e.g. Family Hub) are not officially supported.
- [Caching SkSL shaders](https://docs.flutter.dev/perf/shader#how-to-use-sksl-warmup) is not currently supported. This issue is being tracked by [engine#99](https://github.com/flutter-tizen/engine/issues/99).
- Building a multi-arch TPK is not supported.
- Dart-to-JavaScript (exporting to the web application format) is not supported. This issue is being tracked by [flutter-tizen#245](https://github.com/flutter-tizen/flutter-tizen/issues/245).
- [Hosting a native platform view](https://docs.flutter.dev/development/platform-integration/android/platform-views) (NUI or EFL widget) within a Flutter app is not currently supported. This issue is being tracked by [flutter-tizen#459](https://github.com/flutter-tizen/flutter-tizen/issues/459).

## Plugins

- Firebase-related plugins ([FlutterFire](https://firebase.flutter.dev)) are not currently available for Tizen devices. This issue is being tracked by [flutter-tizen#353](https://github.com/flutter-tizen/flutter-tizen/issues/353). You may also refer to the Firebase REST APIs or the [FlutterFire Dart SDK](https://github.com/invertase/flutterfire_desktop) preview.
- Plugins cannot be invoked from non-root (secondary) isolates. See [plugins#123](https://github.com/flutter-tizen/plugins/issues/123#issuecomment-1084047022) for details.
- Playing DRM-protected video content requires a partner-level certificate. See [flutter-tizen#217](https://github.com/flutter-tizen/flutter-tizen/issues/217#issuecomment-1074889457) for details.
- The webview plugin ([webview_flutter_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/webview_flutter)) is buggy and not recommended for production use.
- There's currently no in-app purchase API available for Tizen. This issue is being tracked by [flutter-tizen#454](https://github.com/flutter-tizen/flutter-tizen/issues/454).

## APIs

- Some system service functions have not been implemented.
  - [`Clipboard`](https://api.flutter.dev/flutter/services/Clipboard-class.html): `getData`, `setData`, `hasStrings` (only works within an app but not across different apps).
  - [`SystemChrome`](https://api.flutter.dev/flutter/services/SystemChrome-class.html): `setApplicationSwitcherDescription`, `setSystemUIOverlayStyle`.
- The dark mode is not supported by the platform. [`platformBrightness`](https://api.flutter.dev/flutter/widgets/MediaQueryData/platformBrightness.html) always reports `Brightness.light`.
- The `Platform.isTizen` property is not available from [`dart:io`](https://api.flutter.dev/flutter/dart-io/dart-io-library.html). The following check may be used instead.<p>
  ```dart
  bool isTizen = Platform.environment.containsKey('TIZEN_API_VERSION');
  ```
- Some [accessibility features](https://docs.flutter.dev/development/accessibility-and-localization/accessibility) may not be supported on some devices. See [flutter-tizen#151](https://github.com/flutter-tizen/flutter-tizen/issues/151#issuecomment-1064857205) for details.
- [ToolbarOptions](https://api.flutter.dev/flutter/widgets/ToolbarOptions-class.html) are by default not displayed when using [`SelectableText`](https://api.flutter.dev/flutter/material/SelectableText-class.html) or [`EditableText`](https://api.flutter.dev/flutter/widgets/EditableText-class.html). See [flutter-tizen#240](https://github.com/flutter-tizen/flutter-tizen/issues/240#issuecomment-1114496833) for a workaround.
- Layout dimensions do not change when a software keyboard is shown. This issue is being tracked by [flutter-tizen#70](https://github.com/flutter-tizen/flutter-tizen/issues/70).

## TV limitations

- Flutter apps cannot be run on 2020 or earlier TV models (Tizen 5.5 or older) due to Samsung TV division's security policies. For more information, see [this comment](https://github.com/flutter-tizen/flutter-tizen/issues/199#issuecomment-906896886).
- For a similar reason, apps created with the `--tizen-language cpp` option cannot be run on TV devices.
- TV devices generally have more limitations than other types of devices. For example, the following sdb commands are not supported by TV devices: `shell`, `dlog`, `push`, `pull`, `root`.
