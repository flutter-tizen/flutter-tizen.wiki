Flutter for Tizen supports three different types of applications to be created using Command Line Interface:

* [UI apps (default)](#ui-apps)
* [Service apps](#service-apps)
* [Hybrid apps (UI and service in one package)](#hybrid-apps)

## UI apps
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

## Service apps
Service apps are applications that run in the background and have no graphical user interface. They can be very useful in performing activities (such as getting sensor data in the background) that need to run periodically or continuously, but do not require any user intervention.

### Creating a service app
To create a service app project, run the `flutter-tizen create` command with the `--app-type service` option. The `--tizen-language` option can be used to specify a preferred language (C++ or C#).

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

Please make sure that you call `WidgetsFlutterBinding.ensureInitialized()` at the beginning of `main` function. Without this call, you might not be able to use platform channels inside your application.

### Changing app behaviors
By default service apps are not restarted automatically, but this behavior can be changed by modifying attributes in `tizen-manifest.xml` file. For more information, please check [Application Attributes](https://docs.tizen.org/application/native/guides/applications/service-app/#application-attributes) chapter in Native Application Guide.

### Communication with service apps
As service apps do not provide any UI to interact with, the only way to exchange commands and messages is to use the [messageport_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/messageport) plugin from the [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repository.

## Hybrid apps
Hybrid apps are applications that combine a UI app and a service app in one TPK package. It allows both parts of the apps to access shared internal resources. The UI part can handle user interactions, and the service part can perform activities that need to run periodically or continuously but do not require any user intervention.

### Creating a hybrid app
To create a hybrid app project, run the `flutter-tizen create` command with the `--app-type multi` option. Hybrid apps currently only support the C++ language.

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
By default service apps are not launched automatically. The `lib/main.dart` sample code provides a basic example of launching and stopping a service app. The app developer should define at which point of the app lifecycle the service app should be launched/stopped.

By default service apps are not restarted automatically, but this behavior can be changed by modifying attributes in `tizen-manifest.xml` file. For more information, please check [Application Attributes](https://docs.tizen.org/application/native/guides/applications/service-app/#application-attributes) chapter in Native Application Guide.

### Communication with service apps
As service apps do not provide any UI to interact with, the only way to exchange commands and messages is to use the [messageport_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/messageport) plugin from the [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repository.
