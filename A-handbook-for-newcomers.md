Note: This page is for developers who want to contribute to the flutter-tizen project but **not** general app developers.

## Where's the source code?

- [flutter/flutter](https://github.com/flutter/flutter) (Flutter SDK)
  - [flutter](https://github.com/flutter/flutter/tree/master/packages/flutter) (the Flutter framework)
  - [flutter_tools](https://github.com/flutter/flutter/tree/master/packages/flutter_tools) (the Flutter CLI tools)
- [flutter/engine](https://github.com/flutter/engine) (the Flutter engine)
  - [dart:ui](https://github.com/flutter/engine/tree/master/lib/ui) (a low level interface of the engine to the Flutter framework)
  - [embedder.h](https://github.com/flutter/engine/blob/master/shell/platform/embedder/embedder.h) (the embedder API)
  - [cpp_client_wrapper](https://github.com/flutter/engine/tree/master/shell/platform/common/client_wrapper) (a C++ abstraction of the engine for use by plugins and apps)
  - [`shell/platform/android`](https://github.com/flutter/engine/tree/master/shell/platform/android) (the Android embedder)
  - [`shell/platform/windows`](https://github.com/flutter/engine/tree/master/shell/platform/windows) (the Windows embedder)
- [flutter-tizen/flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) (the flutter-tizen tool)
  - [`lib`](https://github.com/flutter-tizen/flutter-tizen/tree/master/lib) (the main implementation that extends flutter_tools)
  - [`embedding`](https://github.com/flutter-tizen/flutter-tizen/tree/master/embedding) (the Tizen embeddings written in C++ and C#)
- [flutter-tizen/engine](https://github.com/flutter-tizen/engine) (a Tizen fork of the Flutter engine with minimal modifications)
  - [`shell/platform/tizen`](https://github.com/flutter-tizen/engine/tree/HEAD/shell/platform/tizen) (the Tizen embedder)
  - [Releases](https://github.com/flutter-tizen/engine/releases) (pre-built engine and embedder artifacts)
- [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) (Flutter plugins implemented by the flutter-tizen team)
- [flutter-tizen/tizen_interop](https://github.com/flutter-tizen/tizen_interop) (Dart bindings for Tizen C APIs)

Tip: Apply [these settings](https://github.com/flutter-tizen/flutter-tizen/wiki/Recommended-settings-for-VS-Code) before you browse any source code in VS Code.

## Learning resources

### Must read

- [Flutter architectural overview](https://flutter.dev/docs/resources/architectural-overview)

### Learning Flutter

- [Learning Center: Beginner](https://events.flutter.dev/engage/learn/beginner)
- [Flutter Gallery](https://github.com/flutter/gallery) (API samples)

### What's a custom embedder?

- [Flutter architectural overview: Platform embedding](https://flutter.dev/docs/resources/architectural-overview#platform-embedding)
- [Custom Flutter Engine Embedders](https://github.com/flutter/flutter/wiki/Custom-Flutter-Engine-Embedders)
- [flutter_from_scratch](https://github.com/chinmaygarde/flutter_from_scratch) (a minimal custom embedder for Raspberry Pi)

### Building the Tizen embedder

- [Building the engine from source](https://github.com/flutter-tizen/flutter-tizen/wiki/Building-the-engine-from-source)
- [The GN build system](https://gn.googlesource.com/gn/+/HEAD/docs)

### Getting started with plugin development

- [Writing custom platform-specific code](https://flutter.dev/docs/development/platform-integration/platform-channels) (how platform channels work)
- [Developing packages & plugins](https://flutter.dev/docs/development/packages-and-plugins/developing-packages) (Dart packages and federated plugins)
- [Writing a new plugin to use platform features](https://github.com/flutter-tizen/flutter-tizen/blob/master/doc/develop-plugin.md)

### Others

- [Binding to native code using dart:ffi](https://flutter.dev/docs/development/platform-integration/c-interop)
- [The Engine architecture](https://github.com/flutter/flutter/wiki/The-Engine-architecture)
- [dart compile](https://dart.dev/tools/dart-compile) (Dart's precompiled snapshot types: kernel and AOT)
- [Miscellaneous](https://github.com/flutter-tizen/flutter-tizen/wiki/Miscellaneous)

## Glossary

- **Flutter framework**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **Flutter engine**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **Embedder**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **Embedding**. See the [Flutter wiki](https://github.com/flutter/flutter/wiki/Glossary).
- **flutter_tools**. The `flutter` command line program. The `flutter-tizen` tool can be used as an alternative if you're developing for Tizen devices.
- **Platform channel**. A messaging system around the engine, framework, apps, and plugins. A message codec is used to serialize Dart or C++ values as binary messages before they are sent over platform channels. Some common codecs and channel types (such as [`BasicMessageChannel`](https://api.flutter.dev/flutter/services/BasicMessageChannel-class.html), [`MethodChannel`](https://api.flutter.dev/flutter/services/MethodChannel-class.html), [`EventChannel`](https://api.flutter.dev/flutter/services/EventChannel-class.html)) are already implemented by the Flutter framework (for Dart) and [cpp_client_wrapper](https://github.com/flutter/engine/tree/master/shell/platform/common/client_wrapper/include/flutter) (for C++).
- **Dart FFI**. Dart's mechanism of calling C native functions from Dart code. Somewhat similar to .NET's P/Invoke. For details, see [Flutter architectural overview: Foreign Function Interface](https://flutter.dev/docs/resources/architectural-overview#foreign-function-interface).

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
