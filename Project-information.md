## About

The **flutter-tizen** project aims to offer required tooling and resources for running [Flutter](https://flutter.dev) applications on Tizen devices.

The flutter-tizen project is primarily maintained by engineers at [Samsung Research](https://research.samsung.com) (HQ, SRC-N, SRPOL) through this GitHub organization. The project is also supported by the open source community.

The flutter-tizen software consists of the following major components.

- [The flutter-tizen tool](https://github.com/flutter-tizen/flutter-tizen): A command line tool for building and deploying Flutter apps to Tizen devices. The flutter-tizen tool acts as an unofficial add-on to the [Flutter tools](https://github.com/flutter/flutter/tree/master/packages/flutter_tools).
- [The flutter-tizen embedder](https://github.com/flutter-tizen/engine): A custom Flutter engine embedder for Tizen. The repository is a fork of the [Flutter engine](https://github.com/flutter/engine) and the Tizen platform-specific code is located in the `shell/platform/tizen` directory.
- [The flutter-tizen plugins](https://github.com/flutter-tizen/plugins): Plugin implementations based on Tizen native APIs. All published packages can be downloaded from [pub.dev](https://pub.dev).

## Release plans

There is no regular release schedule for this project. All updates are offered on a best-efforts basis. Not all functions are fully tested, and there could be bugs or missing features although we try to minimize them.

The flutter-tizen tool can be updated by pulling the latest commit of the [flutter-tizen](https://github.com/flutter-tizen/flutter-tizen) repository. The latest builds of the flutter-tizen embedder are rolled to the flutter-tizen tool every 2-4 weeks.

The target framework version of the flutter-tizen tool is synched up with the latest **stable** release of the Flutter framework. This means that the target framework version is increased (roughly) every quarter. We don't provide hotfixes for older releases.