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

Example connection:

    Connecting to 192.168.1.21:4000
    Server attached
    RRP A90010050E1819
    RRP FEA00017000002B80008000025C1008100002C43010000000544...016F79051F01007EB90508000175C564
    RRP F6016603080301F401C2050A0001F501CD05053F01F7AA49
    RRP 000000000000000000
    Configuring Messages
    RRP 000000000000
    RRP 009900000000
    RRP 4000
