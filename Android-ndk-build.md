Using Android ndk-build to compile mxt-app
------------------------------------------

The second build harness uses the Android OS, ndk-build scripts. For this user guide, Android NDK revision 10e is used.
The Android NDK is available from [https://developer.android.com/ndk/downloads](https://developer.android.com/ndk/downloads)

By default, the code will compile with USB driver support. A submodule containing an Android USB library called
libusbdroid is required.

To download the libusbdroid submodule into the root directory of the mxt-app source code, issue the commands:

    git submodule init
    git submodule update

To compile using the Android NDK, type the command: (Ensure ndk-build is added to the PATH)

    ndk-build

An option is available to compile without USB support if desired:

    ndk-build MXTAPP_NO_USB_SUPPORT=true

To compile using enable debug:

    ndk-build NDK-DEBUG=1

To enable PIE support (for Android L)

    ndk-build APP_PLATFORM=arndroid-16

The Android NDK will by default build the code for all non-deprecated ABIs. In this specific case, the build for Android
(arm4-v8a, x86_64, mips64, armeabi-v7a, armeabi, x86, mips) and Linux (32bit, aarch64, arm, armhf, x86) can be found
in the _**/libs**_ subdirectory.

A combined script is also available called _**build-mxt-app.sh**_ which combines the process of creating mxt-app using
both Autotools and Android NDK components. 

This script can be modified to create a custom build script for a specific