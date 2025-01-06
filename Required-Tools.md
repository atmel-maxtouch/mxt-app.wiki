PAGE IS PENDING UPDATES:

The following are tools required to compile mxt-app and instructions on how to load onto Ubuntu.
Ubuntu 16.04 is used for these instructions.

Install autotools

  sudo apt-get install autotools-dev

Install autoconf

  sudo apt-get install autoconf

Install make

   sudo apt install make

Install libtool

   sudo apt-get install libtool-bin

Install an edit tool

   sudo add-apt-repository ppa:webupd8team/sublime-text-3
   sudo apt-get update
   sudo apt-get install sublime-text-installer

Install gawk

  sudo apt install gawk

Install libusb1.0 library

  sudo apt-get install libusb-1.0-0-dev

Install gcc-arm-linux-gnueabihf to compile code

sudo apt-get install gcc-arm-linux-gnueabihf

Install openssl development headers onto Ubuntu, if not already

sudo apt-get install openssl

Install libssl

sudo apt-get install libssl-dev

also install for 32bit if cross compiling with a 64bit machine.

sudo apt-get install libssl-dev:i386

Modifications due to new openssl placement of headers.

 cd /usr/include/openssl/

 sudo ln -s /usr/include/gnutls/openssl.h .

 sudo ln -s ../x86_64-linux-gnu/openssl/opensslconf.h .
