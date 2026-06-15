# Compilation OS prebuilts for art-master

This process should be followed when compilation on art-master fails due to a missing dependency on a CompOS library.

Update the prebuilts by

First set a lunch target to an ARM device then

```
COMPOS_SDK_DIR=${ANDROID_BUILD_TOP}/prebuilts/runtime/mainline/compos/sdk
TARGETS="aosp_x86_64-trunk_staging-userdebug aosp_arm64-trunk_staging-userdebug aosp_riscv64-trunk_staging-userdebug"
for TARGET in $TARGETS;do
    lunch "$TARGET"
    m compos-module-sdk
    unzip -o ${ANDROID_BUILD_TOP}/out/soong/mainline-sdks/compos-module-sdk-current.zip -d ${COMPOS_SDK_DIR} -x "Android.bp"
done
```


If you need to add a new library to the prebuilts then you will need to modify the `compos-module-sdk` target in
`packages/modules/Virtualization/build/compos/Android.bp` then manually unroll the loop from the previous update step.
On each iteration you'll want `git commit` to manually merge Android.bp

```
COMPOS_SDK_DIR=${ANDROID_BUILD_TOP}/prebuilts/runtime/mainline/compos/sdk
cd $COMPOS_SDK_DIR
lunch aosp_x86_64-trunk_staging-userdebug
m compos-module-sdk
unzip -o ${ANDROID_BUILD_TOP}/out/soong/mainline-sdks/compos-module-sdk-current.zip -d ${COMPOS_SDK_DIR}
git add -p Android.bp
```
Now carefully resolve the differences. Building for the x86 target generally removes the arm, arm64 targets and sometimes
can mess up the compile_multilib property. After resolving, discard the uncommited changes to Android.bp and `git add` the
new directories for x86 and x86_64.

Commit the patch and proceed to do the same thing for the ARM and RISC-V architectures
```
lunch aosp_arm64-trunk_staging-userdebug
m compos-module-sdk
unzip -o ${ANDROID_BUILD_TOP}/out/soong/mainline-sdks/compos-module-sdk-current.zip -d ${COMPOS_SDK_DIR}
git add -p Android.bp
```
After patching in the relevant changes, add the arm, arm64 and riscv64 library directories and amend the existing commit.

Your change is now ready to `repo upload`.
