## General

- The official [Flutter extension for VS Code](https://docs.flutter.dev/development/tools/vs-code) does not support Tizen devices. You can use [this workaround](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/debug-app.md) to debug your app using the VS Code debugger and Flutter DevTools.
- The flutter-tizen tool always depends on the latest stable version of the Flutter framework. You can use one of [these tags](https://github.com/flutter-tizen/flutter-tizen/tags) to depend on an older version of the framework.
- Tizen devices that are not listed in [#supported-devices](https://github.com/flutter-tizen/flutter-tizen#supported-devices) (e.g. Family Hub) are not officially supported.
- Building a multi-arch TPK is not supported.
- Dart-to-JavaScript (exporting to the web application format) is not supported. This issue is being tracked by [flutter-tizen#245](https://github.com/flutter-tizen/flutter-tizen/issues/245).
- [Hosting a native platform view](https://docs.flutter.dev/development/platform-integration/android/platform-views) (NUI or EFL widget) within a Flutter app is not currently supported. This issue is being tracked by [flutter-tizen#459](https://github.com/flutter-tizen/flutter-tizen/issues/459).
  - c.f. [Hosting a Flutter view](https://docs.flutter.dev/development/add-to-app) within a native platform view is already [supported](https://github.com/flutter-tizen/flutter-tizen/wiki/Adding-to-existing-app).

## Plugins

- Not all Firebase plugins ([FlutterFire](https://firebase.flutter.dev)) are currently available for Tizen. This issue is being tracked by [flutter-tizen#353](https://github.com/flutter-tizen/flutter-tizen/issues/353).
- Plugins cannot be invoked from non-root (secondary) isolates. See [plugins#123](https://github.com/flutter-tizen/plugins/issues/123#issuecomment-1084047022) for details.
- Playing DRM-protected video content requires a partner-level certificate. See [flutter-tizen#217](https://github.com/flutter-tizen/flutter-tizen/issues/217#issuecomment-1074889457) for details.
- The webview plugin ([webview_flutter_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/webview_flutter)) is currently unstable and not recommended for production use.
- There's currently no in-app purchase API available for Tizen. This issue is being tracked by [flutter-tizen#454](https://github.com/flutter-tizen/flutter-tizen/issues/454).

## APIs

- Some `SystemChrome` functions are not supported due to the platform limitations.
  - [`setApplicationSwitcherDescription`](https://api.flutter.dev/flutter/services/SystemChrome/setApplicationSwitcherDescription.html)
  - [`setEnabledSystemUIMode`](https://api.flutter.dev/flutter/services/SystemChrome/setEnabledSystemUIMode.html) ([partially supported](https://github.com/flutter-tizen/engine/pull/207))
  - [`setSystemUIOverlayStyle`](https://api.flutter.dev/flutter/services/SystemChrome/setSystemUIOverlayStyle.html)
- The [`platformBrightness`](https://api.flutter.dev/flutter/widgets/MediaQueryData/platformBrightness.html) property always returns `Brightness.light` since the platform doesn't support Dark mode.
- The `Platform.isTizen` property is not available from the [`dart:io`](https://api.flutter.dev/flutter/dart-io/dart-io-library.html) package. You may use the [`isTizen`](https://pub.dev/documentation/flutter_tizen/latest/flutter_tizen/isTizen.html) property from the [`flutter_tizen`](https://pub.dev/packages/flutter_tizen) package instead.
- Some [accessibility features](https://docs.flutter.dev/development/accessibility-and-localization/accessibility) may not be supported on specific devices. See [flutter-tizen#151](https://github.com/flutter-tizen/flutter-tizen/issues/151#issuecomment-1064857205) for details.
- [ToolbarOptions](https://api.flutter.dev/flutter/widgets/ToolbarOptions-class.html) are [not by default displayed](https://github.com/flutter-tizen/flutter-tizen/issues/240) when using [`SelectableText`](https://api.flutter.dev/flutter/material/SelectableText-class.html) or [`EditableText`](https://api.flutter.dev/flutter/widgets/EditableText-class.html) ([`TextField`](https://api.flutter.dev/flutter/material/TextField-class.html)). You may explicitly provide a custom context menu by specifying the [`contextMenuBuilder`](https://api.flutter.dev/flutter/material/TextField/contextMenuBuilder.html) parameter of the widgets.
- Layout dimensions do not change when a software keyboard is shown. This issue is being tracked by [flutter-tizen#70](https://github.com/flutter-tizen/flutter-tizen/issues/70).

## TV limitations

- Flutter apps cannot be run on 2020 or earlier TV models (Tizen 5.5 or older) due to Samsung TV division's security policies. For more information, see [this comment](https://github.com/flutter-tizen/flutter-tizen/issues/199#issuecomment-906896886).
- For a similar reason, apps created with the `--tizen-language cpp` option cannot be run on TV devices.
- TV devices generally have more limitations than other types of devices. For example, the following sdb commands are not supported by TV devices: `shell`, `dlog`, `push`, `pull`, `root`.

## Performance

- [Caching SkSL shaders](https://docs.flutter.dev/perf/shader#how-to-use-sksl-warmup) is not supported. The feature has been [disabled](https://github.com/flutter-tizen/engine/issues/99) because it significantly increases the app startup latency.
- The Tizen embedder doesn't currently support the Vulkan rendering backend (only supports EGL and Evas GL). This issue is being tracked by [embedder#4](https://github.com/flutter-tizen/embedder/issues/4).
- [Impeller](https://github.com/flutter/flutter/wiki/Impeller) is not currently available for Tizen. This issue is being tracked by [embedder#15](https://github.com/flutter-tizen/embedder/issues/15).
