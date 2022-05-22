This page contains some useful tips for developing Flutter apps for watch devices.

## Changing the app language

The Tizen-specific part of your app project (the code in the `tizen` directory) can be written in either

- C# (default, universal)
- C++ (not compatible with TV devices)

If your Flutter app will run on non-TV devices only, you can optimize its performance and save memory (by up to 20 MB) by changing its language to C++.

To change the language of an existing app project, re-generate the project with the `--tizen-language cpp` option:

```sh
$ cd my_app

# Delete the `tizen` directory.
$ rm -rf tizen/

# Create the project again.
$ flutter-tizen create --tizen-language cpp .
```

You may back up the content of `tizen/tizen-manifest.xml` before deleting the file if you've modified the file manually.

## Circular app UI design

Flutter apps are rectangular by default, so some part of their UI may become invisible on devices that have non-rectangular screens.

| ![square](https://user-images.githubusercontent.com/40190588/121648107-16d60600-cad2-11eb-8a04-198c9beeceb5.png) | ![circle](https://user-images.githubusercontent.com/40190588/121648093-13427f00-cad2-11eb-8ff1-40801ccb0fc6.png) |
|:-:|:-:|
| _Rendered_ | _Visible_ |

Therefore, when you develop a watch application, you need to carefully design its user interface so that it fits inside the circular watch face gracefully. 

Note: [Xamarin.Forms for Tizen (.NET)](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/platform/other/tizen) has a dedicated [extension package](https://github.com/Samsung/Tizen.CircularUI) that provides UI controls that fit on a circular screen. Unfortunately, there's no such support when you're developing a Flutter application. Thus, you need to either create things from scratch, or find existing widgets that fit your need from [the widget catalog](https://flutter.dev/docs/development/ui/widgets) or [pub.dev](https://pub.dev).

### Drawing circle-shaped widgets

`BoxDecoration` accepts `BoxShape.circle` as an argument.

<table>
<tr>
<td>

![simple-circle](https://user-images.githubusercontent.com/40190588/121656326-556fbe80-cada-11eb-83c3-9adf7d4a35c0.png)

</td>
<td>

```dart
Container(
  width: 100,
  height: 100,
  decoration: BoxDecoration(
    shape: BoxShape.circle,
    color: Colors.grey[500],
  ),
  clipBehavior: Clip.antiAlias,
  child: const Icon(Icons.add, size: 40, color: Colors.white),
)
```

</td>
</tr>
</table>

Some widgets allow styling them with `OutlineBorder` (`ShapeBorder`).

<table>
<tr>
<td>

![circle-button](https://user-images.githubusercontent.com/40190588/121659167-ffe8e100-cadc-11eb-884b-3c2feb9396ea.png)

</td>
<td>

```dart
ElevatedButton(
  child: const Icon(Icons.add, size: 40, color: Colors.white),
  style: ElevatedButton.styleFrom(
    shape: const CircleBorder(),
    primary: Colors.grey[500],
  ),
  onPressed: () {},
)
```
```dart
MaterialButton(
  child: const Icon(Icons.add, size: 40, color: Colors.white),
  shape: const CircleBorder(),
  color: Colors.grey[500],
  onPressed: () {},
)
```

</td>
</tr>
</table>

### Packages on [pub.dev](https://pub.dev)

#### Progress bar

- [percent_indicator](https://pub.dev/packages/percent_indicator)
- [syncfusion_flutter_gauges](https://pub.dev/packages/syncfusion_flutter_gauges)
- [step_progress_indicator](https://pub.dev/packages/step_progress_indicator)
- [flutter_circular_chart](https://pub.dev/packages/flutter_circular_chart)

#### Slider

- [sleek_circular_slider](https://pub.dev/packages/sleek_circular_slider)
- [flutter_circular_slider](https://pub.dev/packages/flutter_circular_slider)

#### Others

- [circle_list](https://pub.dev/packages/circle_list)

### Read more

- [Fancy Progress Indicators in Flutter🎯 — without Custom Paint](https://retroportalstudio.medium.com/fancy-circular-progress-indicator-without-custom-paint-187695f59252) by _Paras Jain_
- [Introducing a new Flutter widget animator](https://ezaldden99.medium.com/introducing-a-new-flutter-widget-animator-b499c1a98ee5) by _Ezaldeen sahb_

## Handling bezel rotation events

Rotary events are triggered by a watch device when its bezel is rotated clockwise or counterclockwise. You can subscribe to the rotary events in your Dart code by importing the [`wearable_rotary`](https://pub.dev/packages/wearable_rotary) plugin package. If you want to implement the scroll effect of [scrollable widgets](https://flutter.dev/docs/development/ui/widgets/scrolling) using the events, refer to the [example code](https://github.com/flutter-tizen/plugins/tree/master/packages/wearable_rotary/example/lib) of the plugin.

## Bluetooth tethering for Internet access

A watch device often doesn't have its own data connectivity (Wi-Fi or cellular network), but uses its paired phone's connection to connect to the Internet. To enable Internet access of your watch apps over a phone network via Bluetooth, you need to configure them to use **web proxy**.

1. Add the following privileges to your app's `tizen-manifest.xml`.

   ```xml
   <privileges>
     <privilege>http://tizen.org/privilege/internet</privilege>
     <privilege>http://tizen.org/privilege/network.get</privilege>
   </privileges>
   ```

1. Add the following dependencies to your app's `pubspec.yaml`. We will use the [tizen_interop](https://github.com/flutter-tizen/tizen_interop) package to directly access a Tizen native API.

   ```yaml
   dependencies:
     ffi: ^1.1.2
     http: ^0.13.4
     tizen_interop:
       git: https://github.com/flutter-tizen/tizen_interop
   ```

1. Define the `getProxyAddress` function as follows which detects the current network type and returns a proxy address in the `HOST:PORT` format when applicable (otherwise `null`).

   ```dart
   import 'dart:ffi';

   import 'package:ffi/ffi.dart';
   import 'package:tizen_interop/4.0/tizen.dart';

   String? getProxyAddress() {
     return using((Arena arena) {
       final Pointer<Pointer<Void>> pConnection = arena();
       if (tizen.connection_create(pConnection) != 0) {
         return null;
       }
       final Pointer<Void> connection = pConnection.value;

       try {
         final Pointer<Int32> pType = arena();
         if (tizen.connection_get_type(connection, pType) != 0) {
           return null;
         }
         // The Ehternet type means that the device is connected to a phone
         // and thus can use a proxy network.
         if (pType.value != connection_type_e.CONNECTION_TYPE_ETHERNET) {
           return null;
         }

         final Pointer<Pointer<Int8>> pProxy = arena();
         const int addressFamily =
             connection_address_family_e.CONNECTION_ADDRESS_FAMILY_IPV4;
         if (tizen.connection_get_proxy(connection, addressFamily, pProxy) != 0) {
           return null;
         }
         arena.using(pProxy.value, calloc.free);

         return pProxy.value.toDartString();
       } finally {
         tizen.connection_destroy(connection);
       }
     });
   }
   ```

1. Use `HttpClient` with the proxy information to establish an HTTP connection.

   ```dart
   import 'dart:io';

   import 'package:http/http.dart';
   import 'package:http/io_client.dart';

   final HttpClient httpClient = HttpClient();

   final String? proxyAddress = getProxyAddress();
   if (proxyAddress != null) {
     httpClient.findProxy = (Uri uri) => 'PROXY $proxyAddress';
   }

   final IOClient http = IOClient(httpClient);
   final Response response = await http
       .get(Uri.parse('https://jsonplaceholder.typicode.com/albums/1'));

   print(response.body);
   ```

