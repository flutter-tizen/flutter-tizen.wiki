## Known errors

- #### Check certificate error [-12] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[install_percent] val[27]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[error] val[-12] error message: :Invalid certificate chain with certificate in
  signature.:<-3>
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[end] val[fail]
  processing result : Check certificate error [-12] failed
  ```
  - Checklist:
    - Do you have a valid certificate? (Default certificates are only for emulators.)
    - Did you sign the TPK with a Samsung certificate? (Tizen certificates are only for emulators.)
    - Did you unlock your GNOME Keyring properly (if connecting to a remote host using SSH)?
  - Possible solutions:
    - Create a new Samsung certificate in Certificate Manager and set it active.
    - Unlocking GNOME Keyring for remote use: https://github.com/flutter-tizen/flutter-tizen/issues/79#issuecomment-848106353

- #### Register application error [-21] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[install_percent] val[72]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[error] val[-21]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[end] val[fail]
  processing result : Register application error [-21] failed
  ```
  - Checklist:
    - Did you try to install a native TPK on a TV device?
  - Possible solutions:
    - Change the Tizen app type from native to .NET, by removing the `tizen` directory and running `flutter-tizen create` again.

- #### install failed[118, -21], reason: Register application error
  ```
  app_id[APPLICATION_ID] installing[72]
  app_id[APPLICATION_ID] install failed[118, -21], reason: Register application error :
  ```
  - Checklist:
    - Is your app ID different from the package ID?
  - Possible solutions:
    - Open `tizen/tizen-manifest.xml` and make sure the app ID exactly matches the package ID.

- #### Unzip error [-23] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[] key[error] val[-23]
  __return_cb req_id[1] pkg_type[tpk] pkgid[] key[end] val[fail]
  processing result : Unzip error [-23] failed
  (or)
  processing result : Out of disc space [-3] failed
  ```
  - Checklist:
    - The device may be running out of disk space.
  - Possible solutions:
    - Remove some applications from the device.

- #### Operation not allowed [-4] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[install_percent] val[25]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[error] val[-4]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[end] val[fail]
  processing result : Operation not allowed [-4] failed
  ```
  - Checklist:
    - The package API version may not be compatible with the selected device.
  - Possible solutions:
    - Change the target API version of your package by modifying `tizen-manifest.xml`.
