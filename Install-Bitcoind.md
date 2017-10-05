## Installing the Bitcoin daemon

The bitcoin daemon on the **offline computer** is used solely to sign
transactions and runs without a blockchain.  Thus even a low-powered computer
such as a Raspberry Pi or an old netbook can serve nicely as your offline
machine.

The bitcoin daemon on the **online computer** requires a complete and
up-to-date blockchain for tracking addresses.  Since its work is more CPU and
disk intensive, a more powerful computer is recommended here.  You'll also
need plenty of free disk space for the rapidly growing blockchain (~150GB at
the time of writing).

Two blockchain operations are especially resource-intensive: **synchronizing
the blockchain** and **importing existing addresses with balances**.  If you
synchronize often (once a week, for example) and take care to import your
addresses **before** spending into them, then it's possible to use a
low-powered computer as your online machine.

### <a name='a_d'>Download:</a>

> **Bitcoin Core:**

>> Go to the Bitcoin Core [download page][01].  Choose the 32-bit or 64-bit
>> versions appropriate for your online and offline computers.  Windows users
>> should choose the executable installer.

> **Bitcoin ABC (optional):**

>> If you wish to transact BCH (Bcash), then download the appropriate [Bitcoin
>> ABC binary][abc] for your system as well.  Windows users should choose the
>> executable installer.

>> *Consider the Bitcoin ABC binaries untrusted software.  The author of the
>> MMGen project makes no guarantees regarding their safety or reliability.*

### <a name='a_i'>Install (both online and offline computers):</a>

> **Bitcoin Core:**

>> **Windows users:** Run the Windows installer with the default settings.
>> **Linux users:** Unpack the archive and copy the bitcoind and bitcoin-cli
>> binaries to /usr/local/bin.

> **Bitcoin ABC (optional):**

>> **Windows users:** Run the Windows installer, installing into the alternate
>> folder C:\Program Files\Bitcoin_ABC.  **Linux users:** Unpack the archive and
>> rename bitcoind to bitcoind-abc. Copy it to /usr/local/bin.

### <a name='a_r'>Run (both online and offline computers):</a>

> **Windows:**

>> In the Windows command-line environment processes don't fork to run in the
>> background, so you'll have to run each daemon in a separate terminal window.
>> If you're running Core only, open an MSYS terminal and start the daemon with
>> the command:

		$ bitcoind

>> To run Bitcoin Core and Bitcoin ABC simultaneously, open two MSYS terminals.
>> In the first, run the command:

		$ /c/Program\ Files/Bitcoin/daemon/bitcoind.exe

>> In the second, run:

		$ mkdir /c/Users/yourusername/AppData/Roaming/Bitcoin_ABC
		$ /c/Program\ Files/Bitcoin_ABC/daemon/bitcoind.exe -rpcport=8442 -datadir=/c/Users/yourusername/AppData/Roaming/Bitcoin_ABC

> **Linux:**

>> Run the Core daemon:

		$ bitcoind -daemon

>> Run the ABC daemon (if applicable):

		$ mkdir ~/.bitcoin-abc
		$ bitcoind-abc -daemon -rpcport=8442 -datadir=~/.bitcoin-abc

> Communicate with your daemons like this:

>> Core:

		$ bitcoin-cli help

>> ABC:

		$ bitcoin-cli -rpcport=8442 help

> Warning: If you're using an existing Bitcoin Core or ABC installation, **move
> your wallet.dat out of harm's way** before starting the daemon.  The new
> wallet now created will be used as your **tracking wallet**.

> If you're connected to the Internet, bitcoind will begin downloading and
> verifying the blockchain.  This can take from several hours to several days
> depending on the speed of your computer and Internet connection.  The initial
> block download can be sped up enormously by adding the `-assumevalid` option,
> followed by a recent block hash, to the command line.  The block hash can be
> found on a blockchain explorer site.

> For the offline daemon you may add the options `-maxconnections=0 -listen=0`
> to the command line.  Note that in the absence of a blockchain the offline
> daemon starts very quickly and uses practically no CPU once running.

[01]: https://bitcoin.org/en/download
[bd]: https://bitcoin.org/bin/blockchain/
[05]: Editing-the-user-path-in-Windows
[abc]: https://download.bitcoinabc.org/
