Flutter for tizen supports three types of applications to be created using Command Line Interface:
* [UI applications (default)](#ui-applications)
* [Service applications](#service-applications)
* [Multi applications (UI and Service in one package)](#multi-applications)

# UI applications
It is a default type of application created for Flutter, supported for cpp and C# language.

## Creating application
To create application you can use `flutter-tizen` tool:
```bash
flutter-tizen create application_name
```
or specify _tizen-language_ manually depending on preferences:
```bash
flutter-tizen create --tizen-language cpp application_name
```


# Service applications
Service applications are applications that run in the background and have no graphical user interface. They can be very useful in performing activities (such as getting sensor data in the background) that need to run periodically or continuously, but do not require any user intervention.

## Creating application
To create application you can use `flutter-tizen` tool, _tizen-language_ can be used depending on preferences to select language(cpp or C#):

```bash
flutter-tizen create --tizen-language cpp --app-type service application_name
```

## Code example
You can use below code to test service application.
```dart
import 'package:flutter/widgets.dart';

int _counter = 0;

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  while (true) {
    print('Counter: $_counter');
    await Future.delayed(const Duration(seconds: 1));
    _counter += 1;
  }
}
```

Please make sure that you call `WidgetsFlutterBinding.ensureInitialized();` at the beginning of `main()` function. Without this call you might not be able to use MethodChannel communication inside your application.


## Changing application behavior
By default service application will not be restarted automatically, but this behavior can be changed by modifying attributes in `tizen-manifest.xml` file. For more information please check [Application Attributes](https://docs.tizen.org/application/native/guides/applications/service-app/#application-attributes) chapter in Native Application Guide.

## Communication with service application
As service application does not provide any UI to interact with, the only way to exchange commands and messages is to use [messageport_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/messageport) plugin from [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repository.

# Multi applications
Multi applications are applications that combine UI application and one service in one TPK file. It allows both parts of application to access shared internal resources. UI part can handle user interactions, service part can be very useful in performing activities (such as getting sensor data in the background) that need to run periodically or continuously, but do not require any user intervention. Multi applications are currently supported only for cpp application language

## Creating application
To create application you can use `flutter-tizen` tool:

```bash
flutter-tizen create --tizen-language cpp --app-type multi application_name
```
Created application will have sample application code in lib/main.dart file, which provides very basic UI+service scenario.
## Code example

UI and service functionality are separated into two _main_ functions, one for UI and one for service:
```dart
Future<void> main() async {
  // Logic implemented in this function will be run in UI application.
  runApp(MyApp());
}

// Below code is an example of working service application, modify it with own logic.
@pragma('vm:entry-point')
Future<void> serviceMain() async {
  // Logic implemented in this function will be run in service application.
}
```

## Changing application behavior
Service application is not launched by default. Template of lib/main.dart provides a basic code for manually launching and stopping a service application. Application developer can define at which point of application lifecycle the service application should be launched/stopped.

By default service application will not be restarted automatically, but this behavior can be changed by modifying attributes in `tizen-manifest.xml` file. For more information please check [Application Attributes](https://docs.tizen.org/application/native/guides/applications/service-app/#application-attributes) chapter in Native Application Guide.

## Communication with service application
As service application does not provide any UI to interact with, the only way to exchange commands and messages is to use [messageport_tizen](https://github.com/flutter-tizen/plugins/tree/master/packages/messageport) plugin from [flutter-tizen/plugins](https://github.com/flutter-tizen/plugins) repository.
