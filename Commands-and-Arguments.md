Finding and Specifying Device
-----------------------------

The following section describes the format of the commands and arguments used with mxt-app. Some commands will
only work if the device feature is available, for example, _**on-demand**_ tests may not be available in all products.

By default, mxt-app will scan available devices and connect to the first I2C device it finds at address 0x4A over the sysfs
interface. If a different **DEVICESTRING** is given, the mxt-app will scan for this device at the specific device location
defined in the string. See the following commands and options examples below:

    -q [--query] : Scan for devices and output a list.

    -d [--device] DEVICESTRING : Connect to a particular device specified by DEVICESTRING which is given
                                 in the same format as output by –query.

There are several connection modes supported for hardware access and used along with the **DEVICESTRING**
argument.

Sysfs
-----

The sysfs interface is used in conjunction with the Linux kernel driver. It accesses sysfs attributes under the following directories:

    I2C
    /sys/bus/i2c/drivers/dddddddd/b-00xx/

    SPI
    /sys/bus/spi/drivers/dddddddd/spib-x/

Where

    d : driver name – atmel_mxt_ts or mchip_spi_ts
    b : I2C adapter bus number
    spi-b : SPI bus number
    xx : I2C address of device
    x : Chip select for SPI device

The sysfs attributes used under this directory to interface to the device are the following

    mem_access : Access to raw I2C and SPI address space using read/write command within the driver

    debug_enable : Output messages from the device to dmesg log as hexadecimal, if enabled. By default, unknown
                   messages not specified by the driver are also dumped into dmesg logs.

    debug_v2_enable, debug_msg, debug_notify : Optional improved binary interface to retrieve messages. Maximum
                                               number of messages held in buffer is 200.

The following are examples on how to specify a particular device found over the sysfs interface:

EXAMPLE: Find specific I2C device on bus adapter #1 at slave address 0x4b

    ./mxt-app -d: sysfs_i2c:1-004b

EXAMPLE: Find a specific SPI device on bus adapter #1 on chip select #3

    ./mxt-app -d: sysfs_spi:1-3