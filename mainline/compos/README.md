# Compilation OS prebuilts for art-master

This process should be followed when compilation on art-master fails due to a missing dependency on a CompOS library.

Update the prebuilts by

```
COMPOS_MODULE_EXPORTS_DIR=${ANDROID_BUILD_TOP}/prebuilts/runtime/mainline/compos/compos_module_exports
m compos_module_exports
rm -rf ${COMPOS_MODULE_EXPORTS_DIR}
unzip -o ${ANDROID_BUILD_TOP}/out/soong/mainline-sdks/compos_module_exports-current.zip -d ${COMPOS_MODULE_EXPORTS_DIR}
```


This will build the `compos_module_exports` target resulting in an
 `compos_module_exports-current.zip`. This zip contains generated bp files and directory structures needed. Simply extracting this zip file into this directory is enough to update the prebuilts.

