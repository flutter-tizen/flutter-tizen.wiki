## List of errors

- #### Check certificate error [-12] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[install_percent] val[27]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[error] val[-12] error message: :Invalid certificate chain with certificate in
  signature.:<-3>
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[end] val[fail]
  processing result : Check certificate error [-12] failed
  ```
  - Possible issues:
    - Do you have an invalid certificate profile?
    - Did you sign the TPK with the partner level distributor certificate?
  - Possible solutions:
    - Create a new certificate profile in Certificate Manager and set it active.

- #### Register application error [-21] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[install_percent] val[72]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[error] val[-21]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[end] val[fail]
  processing result : Register application error [-21] failed
  ```
  - Possible issues:
    - Did you try to install a native TPK on a TV device?
  - Possible solutions:
    - Change the Tizen app type from native to .NET, by removing the `tizen` directory and running `flutter-tizen create` again.

- #### install failed[118, -21], reason: Register application error
  ```
  app_id[APPLICATION_ID] installing[72]
  app_id[APPLICATION_ID] install failed[118, -21], reason: Register application error :
  ```
  - Possible issues:
    - Is your application ID different from the package ID?
  - Possible solutions:
    - Open `tizen/tizen-manifest.xml` and make the application ID exactly match the package ID.

- #### Unzip error [-23] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[] key[error] val[-23]
  __return_cb req_id[1] pkg_type[tpk] pkgid[] key[end] val[fail]
  processing result : Unzip error [-23] failed
  (or)
  processing result : Out of disc space [-3] failed
  ```
  - Possible issues:
    - The device is running out of disk space.
  - Possible solutions:
    - Remove some applications from the device.

- #### Operation not allowed [-4] failed
  ```
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[install_percent] val[25]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[error] val[-4]
  __return_cb req_id[1] pkg_type[tpk] pkgid[PACKAGE_ID] key[end] val[fail]
  processing result : Operation not allowed [-4] failed
  ```
  - Possible issues:
    - The package API version is not compatible with the selected device.
  - Possible solutions:
    - Change the target API version of the package in your `tizen/tizen-manifest.xml`.
