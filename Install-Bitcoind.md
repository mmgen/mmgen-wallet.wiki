## Installing the Bitcoin daemon

The bitcoin daemon on the **offline computer** is used solely to sign
transactions and runs without a blockchain.  Thus even a low-powered computer
such as a netbook will suffice as your offline machine.

The bitcoin daemon on the **online computer** requires a complete and
up-to-date blockchain for tracking addresses.  Since its work is more CPU and
disk intensive, a more powerful computer is recommended here.  You'll also
need plenty of free disk space for the rapidly growing blockchain (~100GB at
the time of writing).

Two blockchain operations are especially resource-intensive: **synchronizing
the blockchain** and **importing existing addresses with balances**.  If you
synchronize often (once a week, for example) and take care to import your
addresses **before** spending into them, then it's possible to use a
low-powered netbook as your online machine.

### Download:

> Go to the Bitcoin Core [main download page][01].  Choose the 32-bit or 64-bit
> versions appropriate for your online and offline computers.

### Install (both online and offline computers):

> **Windows users:**

>> Run the Windows installer. When setup is finished, append the following path
>> to your PATH variable: `C:\Program Files\Bitcoin\daemon`

>> From your MSYS environment, create a new bitcoin configuration file in your
>> text editor:

		$ cd $APPDATA
		$ nano Bitcoin/bitcoin.conf

>> and add the following two lines to it:

		rpcuser=<some username>
		rpcpassword=<some password>

>> Save the file and exit the editor.  Create a bitcoin datadir in your MSYS
>> environment:

		$ mkdir ~/.bitcoin

>> and copy your just-created file to it:

		$ cp Bitcoin/bitcoin.conf ~/.bitcoin

> **Linux users:**

>> Unpack the tar archive and copy the bitcoind executable in bin/ to your
>> execution path or just run it in place.

### Run (both Windows and Linux):

> **On the online computer:**

>> Open a terminal and start bitcoind with the command:

		$ bitcoind -daemon

>> Warning: If you're using an existing Bitcoin Core installation, **move your
>> wallet.dat out of harm's way** before starting bitcoind.  The new wallet now
>> created will be used as your **tracking wallet**.

>> If you're connected to the Internet, bitcoind will begin downloading and
>> verifying the blockchain.  This can take from several hours to several days
>> (depending on the speed of your computer) for an initial download.

> **On the offline computer:**

>> Open a terminal and start bitcoind with the command:

		$ bitcoind -daemon -maxconnections=0 -listen=0

>> Note that in the absence of a blockchain the offline daemon starts very
>> quickly and uses practically no CPU once running.

>> *Note for Windows users:* Under Windows, the bitcoind daemon doesn't fork to
>> run as a background process, so you'll have to keep a separate terminal window
>> open for it.

[01]: https://bitcoin.org/en/download
[bd]: https://bitcoin.org/bin/blockchain/
