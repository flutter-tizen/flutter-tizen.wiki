## About

The flutter-tizen project aims to offer an excellent developer experience and support for running cross-platform [Flutter](https://flutter.dev) applications on Tizen devices.

The project source code is licensed under the [BSD-3-Clause](https://opensource.org/licenses/BSD-3-Clause) license, and is free to download at https://github.com/flutter-tizen.

The project is an official product by Samsung and maintained by engineers at [Samsung Research](https://research.samsung.com) (HQ, SRC-N, SRPOL). We also welcome support and contributions from the open source community.

The project's major components include:

- [The flutter-tizen tool](https://github.com/flutter-tizen/flutter-tizen): A command line tool for building and deploying Flutter apps to Tizen devices. This is an unofficial add-on to the [Flutter CLI tools](https://github.com/flutter/flutter/tree/master/packages/flutter_tools).
- [The flutter-tizen embedder](https://github.com/flutter-tizen/engine): A custom Flutter engine embedder for Tizen. The repository is originally a fork of the [Flutter engine](https://github.com/flutter/engine) and the platform-specific code can be found at [`shell/platform/tizen`](https://github.com/flutter-tizen/engine/tree/HEAD/shell/platform/tizen).
- [The flutter-tizen plugins](https://github.com/flutter-tizen/plugins): Flutter plugins based on Tizen native APIs. The published packages are also available on [pub.dev](https://pub.dev).

## Release plans

This project doesn't have its own release schedule. The project's target framework version is synched up with the [latest stable release](https://docs.flutter.dev/development/tools/sdk/releases) of the Flutter framework. All other updates are offered on a best-efforts basis. Not all functions are fully tested, and there could be bugs or [missing features](https://github.com/flutter-tizen/flutter-tizen/wiki/Limitations) although we try to minimize them.

You can update your local flutter-tizen installation by pulling (`git pull`) its latest commit.