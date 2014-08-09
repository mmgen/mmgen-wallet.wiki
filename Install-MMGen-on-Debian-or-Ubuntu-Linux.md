**Perform the following steps on both your online and offline computers:**

Install the pip Python installer:

		$ sudo apt-get install python-pip

Install required Python modules:

		$ sudo pip install ecdsa scrypt pycrypto bitcoin-python

Install MMGen:

		$ git clone https://github.com/mmgen/mmgen.git
		$ cd mmgen; sudo ./setup.py install

Install vanitygen (optional but recommended):

		$ git clone https://github.com/samr7/vanitygen.git
		(build and put the "keyconv" executable in your path)

At this point you can begin trying out MMGen, creating a test wallet and
generating keys as described in [Getting Started with MMGen][gs].  To be
able to track addresses and create and sign transactions, however, you'll need
to have bitcoin daemons installed on your online and offline machines.

#### Install the offline bitcoind:

Instructions [here][01].

#### Install the online bitcoind:

The bitcoin daemon on the **online machine** is used for tracking addresses and
requires a full blockchain.  Two operations involving the blockchain are
especially CPU-intensive: **synchronizing the blockchain** and **importing
existing addresses with balances**.  If you synchronize often, once every
several days, for example, and take care to import your addresses **before**
spending into them, then even a low-powered notebook will suffice as your online
machine (the author's online and offline machines are both netbooks, by the
way).  Otherwise, a more powerful computer is desirable.  You'll also need
plenty of free disk space for the growing blockchain, about 20GB in size at the
time of this writing.

Watch-only address support has now been included in the master branch of Bitcoin
Core and will be included in the next release.  When that happens, you may
install the [binary build][dl] on your online machine just as you did on your
offline one.  In the meantime, it's possible to download the Bitcoin source code
from Github and compile bitcoind yourself.  On Linux this is a surprisingly easy
process; everything builds right out of the box when the proper dependencies are
installed.

Make sure that the following development packages for the boost library are
installed (package names may vary; the version should be 1.48 or greater, and
version 1.54 on Ubuntu 13.10 is reported not to work):

		libboost-system-dev
		libboost-filesystem-dev
		libboost-program-options-dev
		libboost-chrono-dev
		libboost-test-dev
		libboost-thread-dev

You'll also need the standard build tools such as automake, autoconf and
libtool, but these are probably already on your system if you've done any
compiling from source.

Clone the bitcoin repository from Github, configure, and build:

		$ git clone https://github.com/bitcoin/bitcoin.git
		$ cd bitcoin
		$ ./autogen.sh
		$ ./configure --without-gui
		$ make -j4

If 'configure' complains about a missing libdb version 4.8, you have
two options: either install the libdb4.8-dev package or use the add the
'--with-incompatible-bdb' option to the 'configure' command line.  Be warned
that the latter option will result in your 'wallet.dat' files being incompatible
with the binary bitcoind.

With your online machine connected to the Internet, start the freshly compiled
daemon:

		$ src/bitcoind -daemon

and let it synchronize the blockchain, taking care to **move any existing
wallet.dat out of harm's way** beforehand.  You'll use the new wallet created by
the daemon upon startup as your **tracking wallet**.

**NOTE:** Synchronizing the blockchain from scratch can take days if not weeks,
so if you have no blockchain on your system, or one more than a month or two
old, you're advised to use the [bootstrap.dat][bd] torrent file provided by the
Bitcoin Core developers.  Instructions are provided on the linked page.

Congratulations!  Your MMGen installation is now complete.

[01]: Install-the-Offline-Bitcoind
[dl]: https://bitcoin.org/en/download
[bd]: https://bitcoin.org/bin/blockchain/
[gs]: Getting-Started-with-MMGen
