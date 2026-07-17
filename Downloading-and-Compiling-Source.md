To clone the repository using the following

    git clone git@github.com:atmel-maxtouch/mxt-app.git    /* Using SSH */
    git clone https://github.com/atmel-maxtouch/mxt-app.git    /* Using HTTPS */

On a regular basis, official releases will be tagged in Github. Tagged releases will generally have more comprehensive
testing done for added features or fixes.

Any branches in Github, not merged into “main” may have updates or fixes to be added after testing.

There are two main harnesses to build and compile the mxt-app source from Github.

First is using the components available through GNU autotools. 

The autotools components expect to see the mxt-app source code in the subdirectory **/src**. 
The source code is structured to be portable and can be packaged by tools familiar with the autotools structure.

To compile using autotools:

If compiling for an x86/amd64 machine (i.e. native USB or for the USBtoI2C bridge board)

    ./autogen.sh && make

If compiling to cross-compile: (depends on your compiler tool)

    ./autogen.sh --host=arm-linux-gnueabi && make

    or,

    ./autogen.sh --host-arm-none-linux-gnueabihf && make

To enable debug:

    ./autogen.sh --enable-debug

To enable generation of the man page using pandoc:

    ./autogen.sh --enable-man

To enable generation of an ODT READ.ME doc using pandoc:

    ./autogen.sh --enable-odt

To build the doxygen documentation (this requires doxygen and graphviz to be installed):

    make doc

The second harness uses the Android OS, ndk-build along with the build-mxt-app.sh shell script.

For USB support, the Android USB libraries is required to be downloaded:

To download libusbdroid submodule:

    git submodule init
    git submodule update

Or to build without usb support:

    MXTAPP_NO_USB_SUPPORT := true

To compile using Android NDK:

    ndk-build    /* Some versions of older Android required an older NDK */

To enable debug:

    ndk-build NDK_DEBUG=1

To disable usb support:

    ndk-build MXTAPP_NO_USB_SUPPORT=true

To enable PIE support (for Android L):

    ndk-build APP_PLATFORM=android-16

Binaries will be placed in libs/

The Android NDK is available from https://developer.android.com/tools/sdk/ndk/

### Running on Android

    adb push libs/armeabi/mxt-app /data/local/tmp/
    adb shell /data/local/tmp/mxt-app [command]

If executable permissions have not been set, run:

    adb shell chmod 777 /data/local/tmp/mxt-app