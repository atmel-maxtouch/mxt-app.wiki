List of commands, arguments and examples
----------------------------------------

TCP Socket Commands
-------------------

mxt-app supports connection over TCP using an ASCII protocol which allows mxt-app to act as a bridge so that
maXTouch propriety tools such as Object Server can access the device.

    -C [--bridge-client] *HOST IP_ADDRESS* : Connect over TCP to HOST
    -S [--bridge-server] : Start TCP socket server
    -p [--port] PORT : TCP port (default 4000)

EXAMPLE:

    ./mxt-app -C 192.168.1.5 -p4080

Using this command option, the user can make a connection to the maXTouch Studio GUI tool to do full debugging of the
device.

General Commands
----------------

    -h [--help] : Display a brief summary of available options and exits
    -I [--info] : Print the ID information and object table
    -M [--messages] [*timeout*] : Prints the messages until timeout seconds have passed. If no timeout is provided,
                                  continue until the user presses Ctrl-C. Zero timeout reads once. 
                                  Provide -F [--msg-filter] TYPE option to filter by a specific object.

EXAMPLES -- Display T72 messages for 3 seconds with a filter type for T72

   ./mxt-app -M3 -F72

    MXT MSG:25 10 02 0C 01 00 20 00 00 00
    MXT MSG:25 10 02 0C 01 01 20 00 00 00
    MXT MSG:25 10 02 0C 01 00 20 00 00 00
    MXT MSG:25 10 02 0C 01 01 20 00 00 00
    MXT MSG:25 10 02 0C 01 00 20 00 00 00
    Readmsg: Timeout 3s reached

The following commands will reset, calibrate or save golden references:

    --reset : Reset the device, equivalent to software reset of device
    --calibrate : Sends calibrate command
    -g : Captures and stores a set of golden references, if object is available

The following self-cap tuning commands will request the chip firmware to tune the self-cap parameters and store the
parameters in non-volatile memory (NVRAM) outside the configuration memory area, or as part of the configuration
RAM.

    --self-cap-tune-config : Tune and calibrate the self capacitance settings and store them to the device configuration
                             RAM
    --self-cap-tune-nvram : Tune and calibrate the self capacitance settings and store them to NVRAM with no update to
                            the Config CHECKSUM.

     --version : Print version of mxt-app
     --block-size [*BLOCKSIZE*] : Sets the I2C block size for i2c-dev reads and i2c-dev bootloader writes. (Default 255
                                  bytes).

Configuration File Commands
---------------------------

    --load *FILE* : Upload config from FILE, write to NVRAM, and reset device. The configuration may be in .xcfg or
                    OBP_RAW .raw format.

    --save *FILE* : Save config to FILE in either OBP_RAW .raw or .xcfg format.

    --checksum *FILE* : Read the contents of FILE and recalculate the FILE configuration checksum.


