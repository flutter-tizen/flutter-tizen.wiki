## Changing the app type

There are two different Tizen app types supported by the flutter-tizen tool:

- C# (default; this is the only app type compatible with TV devices)
- C/C++

If you're developing for watch devices, you can optimize your app's performance and save memory (by up to 20 MB) by using C/C++ as the app type.

To change the app type of an existing app project, re-generate the project with the `--tizen-language cpp` option:

```sh
$ cd my_app

# Delete the `tizen` directory.
$ rm -rf tizen/

# Create the project again.
$ flutter-tizen create --tizen-language cpp .
```

If necessary, back up the content of `tizen/tizen-manifest.xml` before deleting the file.

## Circular app UI design

Some part of rendered UI becomes invisible on devices that have non-rectangular screens.

| ![square](https://user-images.githubusercontent.com/40190588/121648107-16d60600-cad2-11eb-8a04-198c9beeceb5.png) | ![circle](https://user-images.githubusercontent.com/40190588/121648093-13427f00-cad2-11eb-8ff1-40801ccb0fc6.png) |
|:-:|:-:|
| _Rendered_ | _Visible_ |

You need to carefully embrace the circular watch face when designing app UI for watches. For example, [Xamarin.Forms for Tizen](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/platform/other/tizen) has a dedicated [extension package](https://github.com/Samsung/Tizen.CircularUI) that provides UI controls that fit on a circular screen. Unfortunately, there's no such support when you're working with Flutter. Thus, you need to either create things from scratch, or find existing widgets that fit your need from [the widget catalog](https://flutter.dev/docs/development/ui/widgets) or [pub.dev](https://pub.dev).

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
  child: Icon(Icons.add, size: 40, color: Colors.white),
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
  child: Icon(Icons.add, size: 40, color: Colors.white),
  style: ElevatedButton.styleFrom(
    shape: CircleBorder(),
    primary: Colors.grey[500],
  ),
  onPressed: () {},
)
```
```dart
MaterialButton(
  child: Icon(Icons.add, size: 40, color: Colors.white),
  shape: CircleBorder(),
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

Rotary events are triggered by watch devices when the bezel is rotated clockwise or counterclockwise. You can subscribe to rotary events in your Dart code by importing the [`wearable_rotary`](https://pub.dev/packages/wearable_rotary) plugin package. If you want to implement the scroll effect of [scrollable widgets](https://flutter.dev/docs/development/ui/widgets/scrolling) using the events, refer to the [example code](https://github.com/flutter-tizen/plugins/tree/master/packages/wearable_rotary/example/lib) of the plugin.
