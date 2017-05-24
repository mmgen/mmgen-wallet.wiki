***Warning: the MMGen installation process on Windows is not easy, and the user
experience is less than optimal.  You're urged to use the prebuilt
[MMGenLive][20] USB image instead.  It's now the preferred way for all non-Linux
users to run MMGen.***

***Windows XP warning: MMGen is no longer officially supported on Windows XP due
to incompatibilities with the Crypto.Random module.  The scripts run, but the
security of your random numbers cannot be guaranteed.  Use at your own risk.***

### 1. Install the Python interpreter:

Grab the [Windows 32-bit installer][09] and run it, accepting the defaults.
Add the Python base and Scripts directories to your [path][08], e.g.
`C:\Python27;C:\Python27\Scripts`.

### 1. Create the build directory:

Enter your MSYS environment, create the directory `/c/build` and move to it.
This is where you'll be unpacking and building archives:

		$ mkdir /build
		$ cd /build

### 2. Build OpenSSL:

Grab the v1.0.x [tarball][06] from openssl.org, unpack and build:

		$ tar.exe -xzf <path to openssl archive>/openssl-1.0.2j.tar.gz
		$ cd openssl-1.0.2j
		$ ./config --openssldir=/usr
		$ make
		$ make install

### 3. Build the Scrypt Python module:

The latest scrypt tarball available from [Python][07] at this writing
(scrypt-0.8.0.tar.gz) has missing files and doesn't build, so grab the latest
[source zipfile][07z] from the scrypt repository, unzip and build:

		$ cd /build
		$ unzip <path to scrypt archive>/91d194b6a6bd.zip
		$ cd mhallin-py-scrypt-91d194b6a6bd

Open the file `setup.py` in your text editor.  Right before the line beginning
with

		scrypt_module = Extension(

add the following lines (with no indentation):

		library_dirs = [r'c:\msys\lib',r'c:\windows\system32']
		includes = [r'c:\msys\include']

Save `setup.py`, build and install:

		$ python setup.py build --compiler=mingw32
		$ python setup.py install

You can ignore the error messages at the end of the build.

Now, to solve a problem with the interpreter not finding the scrypt extension
module, we have to do this little workaround:

		$ cd /c/Python27/lib/site-packages
		$ unzip scrypt*.egg

### 4. Build the pycrypto Python module:

Download the latest pycrypto [tarball][02] from the Python website, unpack and build:

		$ cd /build
		$ tar -xzf <path to pycrypto archive>/pycrypto-2.6.1.tar.gz
		$ cd pycrypto-2.6.1
		$ python setup.py build --compiler=mingw32
		$ python setup.py install

### 5. Install the ecdsa Python module:

Grab the latest python-ecdsa [tarball][03], unpack and build:

		$ cd /build
		$ tar -xzf <path to ecdsa archive>/ecdsa-0.13.tar.gz
		$ cd ecdsa-0.13
		$ python setup.py install

### 7. Install the colorama Python module (optional but recommended):

Grab the colorama [tarball][14], unpack and build:

		$ cd /build
		$ tar -xzf <path to colorama archive>/colorama-0.3.7.tar.gz
		$ cd /c/colorama-0.3.7
		$ python setup.py install

### 8. Install the pexpect Python module (needed for test suite):

Grab the latest pexpect [tarball][15], unpack and build:

		$ cd /build
		$ tar -xzf <path to pexpect archive>/pexpect-4.2.1.tar.gz
		$ cd pexpect-4.2.1
		$ python setup.py install

### 9. Build libsecp256k1:

First you need to fix up some filenames for your build to work:

		$ cd /mingw/bin
		$ cp autoconf-* autoconf
		$ cp automake-* automake
		$ cp aclocal-* aclocal
		$ cp autoreconf-* autoreconf

Now get the latest libsecp256k1 [zip archive][11] from GitHub, unpack, build and
install:

		$ cd /build
		$ unzip.exe <path to libsecp256k1 archive>/master.zip
		$ cd secp256k1-master
		$ ./autogen.sh
		$ ./configure
		$ make
		$ make install

### 10. Install MMGen:

Get the [zip archive][10] from GitHub, unpack and install:

		$ cd /build
		$ unzip.exe <path to mmgen archive>/stable_mswin.zip
		$ cd mmgen-stable_mswin
		$ python setup.py build --compiler=mingw32
		$ python setup.py install

After first installing and starting the [Bitcoin daemon][77], you may then run
the MMGen test suite to make sure your installation's working:

		$ test/test.py

[02]: https://pypi.python.org/packages/60/db/645aa9af249f059cc3a368b118de33889219e0362141e75d4eaf6f80f163/pycrypto-2.6.1.tar.gz#md5=55a61a054aa66812daf5161a0d5d7eda
[03]: https://pypi.python.org/packages/f9/e5/99ebb176e47f150ac115ffeda5fedb6a3dbb3c00c74a59fd84ddf12f5857/ecdsa-0.13.tar.gz#md5=1f60eda9cb5c46722856db41a3ae6670
[06]: https://www.openssl.org/source/openssl-1.0.2j.tar.gz
[07]: https://pypi.python.org/pypi/scrypt/
[07z]: https://bitbucket.org/mhallin/py-scrypt/get/91d194b6a6bd.zip
[08]: Editing-the-user-path-in-Windows
[09]: https://www.python.org/ftp/python/2.7.12/python-2.7.12.msi
[10]: https://github.com/mmgen/mmgen/archive/stable_mswin.zip
[13]: Getting-Started-with-MMGen
[14]: https://pypi.python.org/packages/f0/d0/21c6449df0ca9da74859edc40208b3a57df9aca7323118c913e58d442030/colorama-0.3.7.tar.gz#md5=349d2b02618d3d39e5c6aede36fe3c1a
[20]: https://github.com/mmgen/MMGenLive
[77]: Install-Bitcoind
