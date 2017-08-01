Make sure that the following development packages for the boost library are
installed (package names may vary; the version should be 1.48 or greater, and
version 1.54 on Ubuntu 13.10 is reported not to work):

		sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-program-options-dev libboost-chrono-dev libboost-test-dev libboost-thread-dev

You'll also need some standard dependencies if they're not already on your system:

		sudo apt-get install build-essential libtool autotools-dev autoconf pkg-config libssl-dev libdb-dev libdb++-dev libevent-dev

Clone the bitcoin repository from Github, configure, and build:

		$ git clone https://github.com/bitcoin/bitcoin.git
		$ cd bitcoin
		$ ./autogen.sh
		$ ./configure --without-gui --with-incompatible-bdb
		$ make -j4

The '-j4' option will speed the build process up by using 4 cores of a 4-core
processor, if you have them.  If overheating issues are a problem for your CPU
or you're short on memory, you may want to omit it or use '-j2'. Due to lack of
memory, the build will probably fail on a Raspberry PI or similar hardware,
even with optimization turned off.

For more detailed build information, consult the file [doc/build-unix.md][bu]
in the bitcoin source repository.

Your freshly compiled bitcoind daemon is now in the src/ directory.  Refer to
**Run:** on the [binary installation page][01] for instructions on running
bitcoind.

[01]: Install-Bitcoind
[dl]: https://bitcoin.org/en/download
[gs]: Getting-Started-with-MMGen
[bu]: https://github.com/bitcoin/bitcoin/blob/master/doc/build-unix.md
