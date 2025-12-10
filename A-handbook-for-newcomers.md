Note: This page is for developers who want to contribute to the flutter-tizen project but **not** general app developers.

## Where's the source code?

- [flutter/flutter](https://github.com/flutter/flutter) (Flutter SDK)
  - [flutter](https://github.com/flutter/flutter/tree/master/packages/flutter) (the Flutter framework)
  - [flutter_tools](https://github.com/flutter/flutter/tree/master/packages/flutter_tools) (the Flutter CLI tools)
- [flutter/engine](https://github.com/flutter/flutter/tree/master/engine) (the Flutter engine)
  - [dart:ui](https://github.com/flutter/flutter/tree/master/engine/src/flutter/lib/ui) (a low level interface of the engine to the Flutter framework)
  - [embedder.h](https://github.com/flutter/flutter/blob/master/engine/src/flutter/shell/platform/embedder/embedder.h) (the embedder API)
  - [cpp_client_wrapper](https://github.com/flutter/flutter/tree/master/engine/src/flutter/shell/platform/common/client_wrapper) (a C++ abstraction of the engine for use by plugins and apps)
  - [`//shell/platform/android`](https://github.com/flutter/flutter/tree/master/engine/src/flutter/shell/platform/android) (the Android embedder)
  - [`//shell/platform/windows`](https://github.com/flutter/flutter/tree/master/engine/src/flutter/shell/platform/windows) (the Windows embedder)
- [flutter-tizen/flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) (the flutter-tizen tool)
  - [`//lib`](https://github.com/flutter-tizen/flutter-tizen/tree/master/lib) (the main source code that depends on and extends flutter_tools)
  - [`//embedding`](https://github.com/flutter-tizen/flutter-tizen/tree/master/embedding) (Tizen embeddings for C++ and C# apps)
- [flutter-tizen/engine](https://github.com/flutter-tizen/flutter/tree/master/engine) (a fork of the Flutter engine with minimal modifications)
- [flutter-tizen/embedder](https://github.com/flutter-tizen/embedder) (the Tizen embedder)
  - [`//flutter/shell/platform/tizen`](https://github.com/flutter-tizen/embedder/tree/master/flutter/shell/platform/tizen) (the main source code)
- [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) (Flutter plugins written for Tizen)
- [flutter-tizen/tizen_interop](https://github.com/flutter-tizen/tizen_interop) (Dart bindings for Tizen C APIs)

Tip: Apply [these settings](https://github.com/flutter-tizen/flutter-tizen/wiki/Recommended-settings-for-VS-Code) before you browse any source code in VS Code.

## Learning resources

### Must read

- [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview)

### What's a custom embedder?

- [Flutter architectural overview: Platform embedding](https://docs.flutter.dev/resources/architectural-overview#platform-embedding)
- [Custom Flutter Engine Embedders](https://github.com/flutter/flutter/wiki/Custom-Flutter-Engine-Embedders)
- [flutter_from_scratch](https://github.com/chinmaygarde/flutter_from_scratch) (a minimal custom embedder for Raspberry Pi)

### Getting started with plugin development

- [Writing custom platform-specific code](https://docs.flutter.dev/development/platform-integration/platform-channels) (how platform channels work)
- [Developing packages & plugins](https://docs.flutter.dev/development/packages-and-plugins/developing-packages) (Dart packages and federated plugins)
- [Writing a flutter-tizen plugin](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/develop-plugin.md)

### Flutter sample apps

- [Flutter Gallery](https://github.com/flutter/gallery)
- [Flutter samples](https://github.com/flutter/samples)
- [Wonderous](https://github.com/gskinnerTeam/flutter-wonderous-app)

### Others

- [Dart language](https://dart.dev/samples)
- [C interop using dart:ffi](https://dart.dev/guides/libraries/c-interop)
- [The Engine architecture](https://github.com/flutter/flutter/wiki/The-Engine-architecture)
- [The GN build system](https://gn.googlesource.com/gn/+/HEAD/docs) (the build system used for building the engine and embedder)
- [dart compile](https://dart.dev/tools/dart-compile) (Dart's precompiled snapshot types: kernel and AOT)

## Glossary

- **Flutter framework**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **Flutter engine**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **Embedder**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **Embedding**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **flutter_tools**. The `flutter` command line program. The `flutter-tizen` tool can be used as an alternative if you're developing for Tizen devices.
- **Platform channel**. A messaging system around the engine, framework, apps, and plugins. A message codec is used to serialize Dart or C++ values as binary messages before they are sent over platform channels. Some common codecs and channel types (such as [`BasicMessageChannel`](https://api.flutter.dev/flutter/services/BasicMessageChannel-class.html), [`MethodChannel`](https://api.flutter.dev/flutter/services/MethodChannel-class.html), [`EventChannel`](https://api.flutter.dev/flutter/services/EventChannel-class.html)) are already implemented by the Flutter framework (for Dart) and [cpp_client_wrapper](https://github.com/flutter/engine/tree/main/shell/platform/common/client_wrapper/include/flutter) (for C++).
- **Dart FFI**. Dart's mechanism of calling C native functions from Dart code. Somewhat similar to .NET's P/Invoke. For details, see [Flutter architectural overview: Foreign Function Interface](https://docs.flutter.dev/resources/architectural-overview#foreign-function-interface).

## TPK structure

A typical Flutter app package consists of the following files.

```sh
tpkroot
├── bin
│   ├── Runner.dll                   # The main executable (compiled App.cs)
│   └── Tizen.Flutter.Embedding.dll  # The embedding assembly (referenced by Runner.dll)
├── lib
│   ├── libapp.so                    # AOT compiled Dart code (app + framework)
│   ├── libflutter_engine.so         # The Flutter engine
│   ├── libflutter_tizen.so          # The Tizen embedder
│   └── libflutter_plugins.so        # Compiled native plugins (if any)
├── res
│   ├── flutter_assets
│   │   └── ...                      # Asset files (fonts, images, and etc.)
│   └── icudtl.dat                   # The ICU data file
├── shared
│   └── res
│       └── ic_launcher.png          # The icon file
└── tizen-manifest.xml               # The manifest file
```

The above tree represents a release TPK structure. In case of a debug TPK, the AOT snapshot `libapp.so` is replaced with the following three kernel snapshots (intermediate representation of Dart code which is to be JIT compiled by the Dart VM at runtime).

```sh
tpkroot
└── res
    └── flutter_assets
        ├── vm_snapshot_data
        ├── isolate_snapshot_data
        └── kernel_blob.bin
```
