# Compilation OS prebuilts for art-master

This process should be followed when compilation on art-master fails due to a missing dependency on a CompOS library.

Update the prebuilts by

```
COMPOS_SDK_DIR=${ANDROID_BUILD_TOP}/prebuilts/runtime/mainline/compos/sdk
m compos-module-sdk
rm -rf ${COMPOS_SDK_DIR}
unzip -o ${ANDROID_BUILD_TOP}/out/soong/mainline-sdks/compos-module-sdk-current.zip -d ${COMPOS_SDK_DIR}
```


This will build the `compos-module-sdk` target resulting in an
 `compos-module-sdk-current.zip`. This zip contains generated bp files and directory structures needed. Simply extracting this zip file into this directory is enough to update the prebuilts.

