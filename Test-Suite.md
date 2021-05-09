## Introduction

In addition to low-level subsystems, the suite tests the overall operation of
MMGen’s commands by running them interactively as a user would.  Thus the test
suite is useful not only for ensuring the MMGen system is correctly installed
and working on your platform but also for learning how it works.

BTC-only testing requires only Bitcoin Core to be installed.  Altcoin testing
requires various helper programs and libraries.  Installation instructions for
these are provided below.  Non-standard RPC ports and data directories are
always used, so there’s no need to stop your running node or nodes.

On Linux/x86\_64 with a reasonably fast processor, the full suite should run in
under 15 minutes when invoked with the `-F` option.  Execution times on other
platforms may be much slower.

## Quick start

### BTC-only testing

Clone the Bitcoin Core repo somewhere on your system:

	$ git clone https://github.com/bitcoin/bitcoin

Install the Bitcoin Core daemon [(source)][sd] [(binaries)][bd].

Point the test suite to your copy of the Bitcoin Core repo: 

	$ export CORE_REPO_ROOT=/path/to/bitcoin/core/repo

CD to the MMGen repository root and build without installing:

	$ cd path/to/mmgen/repo
	$ python3 setup.py build

Run the test suite, skipping altcoin tests:

	$ test/test-release.sh -F noalt

### Complete testing (BTC plus all supported altcoins)

Make sure the [Bitcoin Cash Node][cnd], [Litecoin][ld] and [Monero][md]
daemons are installed on your system.

Install [OpenEthereum, the Ethereum dependencies][oe] and the [Solidity
compiler][sc] as described on the Altcoin-and-Forkcoin-Support page.

In addition, you must install the following helper programs and libraries (MSYS2
users can omit MoneroPy, Zcash-Mini and Ethkey):

#### Pycoin

	$ git clone https://github.com/richardkiss/pycoin
	$ cd pycoin
	$ sudo python3 ./setup.py install
	$ cd ..

#### MoneroPy

	$ git clone https://github.com/bigreddmachine/MoneroPy
	$ cd MoneroPy
	$ sudo python3 ./setup.py install
	$ cd ..

#### Vanitygen Plus

    $ git clone https://github.com/exploitagency/vanitygen-plus
	$ cd vanitygen-plus
	$ make keyconv # mingw32-make.exe keyconv on MSYS2
	$ sudo install --strip keyconv /usr/local/bin
	$ cd ..

#### Zcash-Mini

	$ sudo apt-get install golang  # skip this if Go is already installed
    $ git clone https://github.com/FiloSottile/zcash-mini
    $ cd zcash-mini
	$ make
	$ sudo install --strip ./bin/zcash-mini /usr/local/bin
	$ cd ..

#### Ethkey

Download the ethkey [binary][ekb] for your architecture and copy it to `/usr/local/bin`.

Alternatively, you may build ethkey from source:

	$ sudo apt-get install rustc  # skip this if Rust is already installed
	$ git clone https://github.com/openethereum/openethereum
	$ cd openethereum
	$ git checkout v2.6.6 # this version builds on ARM boards - your mileage may vary
	$ cargo build -p ethkey-cli --release
	$ sudo install --strip ./target/release/ethkey /usr/local/bin
	$ cd ..

Now you can run the test suite for all coins:

	$ test/test-release.sh -F

## Overview of the individual tests

`test/test-release.sh` is just a simple shell script that invokes the test
scripts with various options and arguments to ensure complete coverage of
MMGen’s functionality.  Launch the script with the `-t` option to view the
invocations without running them.

The test scripts themselves are all located in the `test/` directory and bear
the `.py` extension.  They may be run individually if desired.  Options and
arguments required by the tests are described in detail on their help screens.

High-level testing of the MMGen system is performed by `test/test.py`, which
uses the `pexpect` library to simulate interactive operation of MMGen user
commands.  Launching `test/test.py` with the `-e` option will display the
commands’ output on the screen as they’re being run.

| Test                  | What it tests                                        |
|:----------------------|:-----------------------------------------------------|
| `test/colortest.py`   | terminfo parsing; terminal colors                    |
| `test/gentest.py`     | key/address generation - profiling and data validity |
| `test/hashfunc.py`    | native SHA2 and Keccak implementations               |
| `test/objtest.py`     | MMGen data objects - creation and error handling     |
| `test/objattrtest.py` | MMGen data objects - immutable attributes            |
| `test/scrambletest.py`| HMAC scramble strings used in key/password derivation|
| `test/test.py`        | overall operation of MMGen commands                  |
| `test/tooltest.py`    | the `mmgen-tool` utility - overall operation         |
| `test/tooltest2.py`   | the `mmgen-tool` utility - data validity             |
| `test/unit_tests.py`  | low-level subsystems                                 |

[sd]: Install-Bitcoind-from-Source-on-Debian-or-Ubuntu-Linux
[bd]: Install-Bitcoind
[md]: https://getmonero.org/downloads/#linux
[ad]: https://download.bitcoinabc.org/
[cnd]: https://bitcoincashnode.org/
[ld]: https://download.litecoin.org/litecoin-0.17.1/
[oe]: Altcoin-and-Forkcoin-Support#a_oe
[sc]: Altcoin-and-Forkcoin-Support#a_dt
[ekb]: https://vanity-service.parity.io/parity-binaries?format=markdown&version=v2.7.2
