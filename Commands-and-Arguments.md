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

Register READ/WRITE Commands
----------------------------

    -R [--read] : Read data from the device, arguments required.
    -W {--write] : Write data to the device, arguments required.
    -n [--count] *COUNT* : read/write COUNT registers
    -f [--format] : format register output
    -I [--instance] *INSTANCE* : select object INSTANCE
    -T [--type] *TYPE* : select object TYPE
    -r [--register} *REGISTER* : start at REGISTER (offset in object when used with TYPE)
    --zero : zero all configuration settings, requires separate BACKUP

EXAMPLE – Read 10 bytes from T100 Instance 2 byte offset 2 formatted

    ./mxt-app -R -n10 -f -I2 -T100 -r2

    SPT_SELFCAPTUNINGPARAMS_T110
    02: 0x89 137 1000 1001
    03: 0x00 0 0000 0000
    04: 0x87 135 1000 0111
    05: 0x00 0 0000 0000
    06: 0x7D 125 0111 1101
    07: 0x00 0 0000 0000
    08: 0x79 121 0111 1001
    09: 0x00 0 0000 0000
    10: 0x5E 94 0101 1110
    11: 0x00 0 0000 0000

EXAMPLE – Read first 7 bytes of Infoblock

    ./mxt-app -R -n7 -r0
    A6 1C 20 AA 0E 18 22

EXAMPLE – Read T7 Power Config object

    ./mxt-app -R -T7
    FF FF 32 42 00 00 00

EXAMPLE – Zero first two bytes of T7

    ./mxt-app -W -T7 0000

EXAMPLE – Write T100 byte 30 value of 60 (decimal)

    ./mxt-app -W -n1 –T100 -r30 60

Bootloader Commands
-------------------

The following commands are used to access the bootloader for information and flashing.

    --bootloader-version : Query and print ID and version of bootloader.
    --flash *FIRMWARE* : Flash *FIRMWARE* to device. The firmware file should be in .enc format.

In bootloader mode the device will cease normal operation until firmware is sent. The I2C address or USB PID will change. 
The only valid command in this mode is --flash. A hard power cycle will return the device to normal Object Protocol mode, unless the firmware image is corrupted. This command is only provided for debugging purposes: in most cases --flash will manage the change to/from bootloader mode before/after
flash. Note that the i2c-dev interface is preferred when using –flash command on any I2C maXTouch device.

    --reset-bootloader : Reset device in bootloader mode. 

In bootloader mode the device will cease normal operation until
firmware is sent. The I2C address or USB PID will change. The only valid command in this mode is --flash. A hard power
cycle will return the device to normal Object Protocol mode, unless the firmware image is corrupted. This command is
only provided for debugging purposes: in most cases --flash will manage the change to/from bootloader mode before/after
flash. Note that the i2c-dev interface is preferred when using –flash command on any I2C maXTouch device.

If the SPI interface is used, the -d [--device] option is required along with a valid **DEVICESTRING**.

EXAMPLE: Firmware program device on SPI interface using bus #1, chip select #3

    ./mxt-app –d sysfs_spi:1-3 –flash filename.enc

    --firmware-version *VERSION* : mxt-app is unaware of the firmware version in the .enc file.  This switch argument can be
                                   used to check firmware VERSION before and after flashing.  It will skip the flash process
                                   if the firmware version is already matches.  It will also check for a successful flash on
                                   completion.  Format of *VERSION* must match the format 1.0.AA
