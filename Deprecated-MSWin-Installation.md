***NOTE: these deprecated MSWin installation instructions are provided for
informational purposes only.  They require an [older version][ov] of MMGen which
lacks many current features such as Subwallets and Ethereum support.  Use at
your own risk!***

### Install MMGen under MinGW-64 (Windows 7 and later) (DEPRECATED)

Complete these three steps:

> 1. Install [MinGW-64 and MSYS][01], if you haven't already;
> 2. Install [MMGen's dependencies][02] (excluding the bitcoin daemons) and MMGen itself; and
> 3. [Install the offline and online bitcoin daemons (bitcoind)][07].  Note that
     Bitcoin Core v0.16.3 or older must be used.  More recent versions of the
	 Core daemon will not work.

### Install MMGen under MSYS (Windows XP) (DEPRECATED)

***Windows XP warning: MMGen is no longer officially supported on Windows XP due
to incompatibilities with the Crypto.Random module.  The scripts run, but the
security of your random numbers cannot be guaranteed.  Use at your own risk.***

Complete these three steps:

> 1. Install [MinGW and MSYS][03], if you haven't already;
> 2. Install [MMGen's dependencies][04] (excluding the bitcoin daemons) and MMGen itself; and
> 3. [Install the offline and online bitcoin daemons (bitcoind)][07].  Note that
     Bitcoin Core v0.16.3 or older must be used.  More recent versions of the
	 Core daemon will not work.

### Using MMGen

When your installation is complete, proceed to [**Getting Started with MMGen**][08].

[01]: Install-MinGW-64-and-MSYS-on-Microsoft-Windows
[02]: Install-MMGen-and-Its-Dependencies-on-Microsoft-Windows
[03]: Install-MinGW-and-MSYS-on-Windows-XP
[04]: Install-MMGen-and-Its-Dependencies-on-Windows-XP
[07]: Install-Bitcoind
[08]: Getting-Started-with-MMGen
[ov]: https://github.com/mmgen/mmgen/releases/tag/v0.9.8
