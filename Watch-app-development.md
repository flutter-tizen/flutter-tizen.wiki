## Changing the app type

There are two different Tizen app types supported by the flutter-tizen tool:

- C# (default; this is the only app type compatible with TV devices)
- C/C++

If you're developing for watch devices, you can optimize your app's performance and save memory (by up to 20 MB) by choosing C/C++ as its app type.

To change the app type of an existing app project, re-generate the project with the `--tizen-language cpp` option:

```sh
$ cd my_app

# Delete the `tizen` directory.
$ rm -rf tizen/

# Create the project again.
$ flutter-tizen create --tizen-language cpp .
```

Make sure to back up the content of `tizen/tizen-manifest.xml` before deleting if you've edited anything in the file manually.

## Circular app UI design

To be detailed.
