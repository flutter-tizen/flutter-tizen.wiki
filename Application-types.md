You can create three different types of app projects using the `flutter-tizen create` command.

* [UI app (default)](#ui-app)
* [Service app](#service-app)
* [Multi-project app (UI and service apps in one package)](#multi-project-app)

## UI app
This is the default type of application suited for most Flutter applications.

### Creating a UI app
To create a UI app project, use the `flutter-tizen create` command.

```bash
flutter-tizen create app_name
```

Optionally, you can use the `--tizen-language` option to specify a preferred language (C++ or C#).

```bash
flutter-tizen create --tizen-language cpp app_name
```

## Service app
Service apps are applications that run in the background and have no graphical user interface. They can be very useful in performing activities (such as getting sensor data in the background) that need to run periodically or continuously, but do not require any user intervention.

### Creating a service app
To create a service app project, use the `flutter-tizen create` command with the `--app-type service` option. The `--tizen-language` option can be used to specify your preferred language (C++ or C#).

```bash
flutter-tizen create --tizen-language cpp --app-type service app_name
```

The created project contains sample app code in its `lib/main.dart` file which looks like:

```dart
import 'package:flutter/widgets.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  int counter = 0;
  while (true) {
    print('Counter: ${counter++}');
    await Future.delayed(const Duration(seconds: 1));
  }
}
```

Please make sure to call `WidgetsFlutterBinding.ensureInitialized()` at the beginning of your app's `main` function. Without this call, you might not be able to use platform channels in your app.

### Changing app behaviors
By default, service apps are not restarted automatically, but this behavior can be changed by setting the `auto-restart` and `on-boot` attributes in `tizen-manifest.xml`. For more information, please check the [Application Attributes](https://docs.tizen.org/application/native/guides/applications/service-app/#application-attributes) chapter in Tizen Docs.

### Communication with service apps
As service apps do not provide any UI to interact with, the only way to exchange commands and messages is to use the [messageport_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/messageport) plugin from the [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repository.

## Multi-project app
A [multi-project app](https://docs.tizen.org/application/native/tutorials/process/app-dev-process/#developing-multiple-projects-as-a-combined-package) is an application that comes with both UI and service apps in one TPK package. It allows both parts of the apps to access their internal shared resources. The UI part can handle user interactions, and the service part can perform activities that need to run periodically or continuously but do not require any user intervention.

### Creating a multi-project app
To create a multi-project app, use the `flutter-tizen create` command with the `--app-type multi` option. Multi-project apps currently only support the C++ language.

```bash
flutter-tizen create --tizen-language cpp --app-type multi app_name
```

The created project contains sample app code in its `lib/main.dart` file which looks like:

```dart
void main() {
  // Logic implemented in this function will be run in UI app.
  runApp(const MyApp());
}

@pragma('vm:entry-point')
void serviceMain() {
  // Logic implemented in this function will be run in service app.
}
```

### Changing app behaviors
By default, service apps are not launched automatically. The `lib/main.dart` sample code provides a basic example of launching and stopping a service app from a UI app. The app developer should define at which point of the app lifecycle the service app should be launched and stopped.

By default, service apps are not restarted automatically, but this behavior can be changed by setting the `auto-restart` and `on-boot` attributes in `tizen-manifest.xml`. For more information, please check the [Application Attributes](https://docs.tizen.org/application/native/guides/applications/service-app/#application-attributes) chapter in Tizen Docs.

### Communication with service apps
As service apps do not provide any UI to interact with, the only way to exchange commands and messages is to use the [messageport_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/messageport) plugin from the [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repository.
