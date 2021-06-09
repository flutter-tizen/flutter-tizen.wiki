Service applications are applications that run in the background and have no graphical user interface. They can be very useful in performing activities (such as getting sensor data in the background) that need to run periodically or continuously, but do not require any user intervention.

## Creating application

To create application you can use `flutter-tizen` tool:

```bash
flutter-tizen create --tizen-language cpp --tizen-service application_name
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