***Warning: the MMGen installation process on Windows is not easy, and the user
experience is less than optimal.  You're urged to use the prebuilt
[MMGenLive][20] USB image instead.  It's now the preferred way for all non-Linux
users to run MMGen.***

### 1. Install the Python interpreter:

Grab the [Windows 32-bit installer][09] and run it, accepting the defaults.
Add the Python base and Scripts directories to your [path][08], e.g.
`C:\Python27;C:\Python27\Scripts`.

### 1. Create the build directory:

Enter your MSYS environment, create the directory `/c/build` and move to it.
This is where you'll be unpacking and building archives:

		$ mkdir /c/build
		$ cd /c/build

### 2. Build OpenSSL:

Grab the v1.0.x [tarball][06sc] from openssl.org, unpack and build:

		$ tar.exe -xzf <path to openssl archive>/openssl-1.0.2j.tar.gz
		$ cd openssl-1.0.2j
		$ ./config --openssldir=/usr
		$ make
		$ make install

### 3. Build the Scrypt Python module:

The latest scrypt tarball available from [Python][07] at this writing
(scrypt-0.8.0.tar.gz) has missing files and doesn't build, so unless this has
been fixed, you must grab the source from the scrypt repository using mercurial
(you'll have to install mercurial for Windows if it's not installed) and copy it
to your build directory:

		From Windows:
		> hg clone https://bitbucket.org/mhallin/py-scrypt
		... copy to c:\build

		From MSYS:
		$ cd /c/build/py-script

Open the file `setup.py` in your text editor.  Right before the line beginning
with

		scrypt_module = Extension(

add the following lines (with no indentation):

		library_dirs = ['c:\msys\lib','c:\windows\system32']
		includes = ['c:\msys\include']

Save `setup.py`, build and install:

		$ python setup.py build --compiler=mingw32
		$ python setup.py install

You can ignore the error messages at the end of the build.

Now, to solve a problem with the interpreter not finding the scrypt extension
module, we have to do this little workaround:

		$ cd /c/Python27/lib/site-packages
		$ unzip scrypt*.egg

### 4. Build the pycrypto Python module:

Download the latest pycrypto [tarball][02sc] from the Python website, unpack and build:

		$ cd /c/build
		$ tar -xzf <path to pycrypto archive>/pycrypto-2.6.1.tar.gz
		$ cd pycrypto-2.6.1
		$ python setup.py build --compiler=mingw32
		$ python setup.py install

### 5. Install the ecdsa Python module:

Grab the latest python-ecdsa [tarball][03sc], unpack and build:

		$ cd /c/build
		$ tar -xzf <path to ecdsa archive>/ecdsa-0.13.tar.gz
		$ cd ecdsa-0.13
		$ python setup.py install

### 7. Install the colorama Python module (optional but recommended):

Grab the colorama [tarball][14sc], unpack and build:

		$ cd /c/build
		$ tar -xzf <path to colorama archive>/colorama-0.3.7.tar.gz
		$ cd /c/colorama-0.3.7
		$ python setup.py install

### 8. Install MMGen:

Get the [zip archive][10b] from GitHub, unpack and install:

		$ cd /c/build
		$ unzip.exe <path to mmgen archive>/stable_mswin.zip
		$ cd mmgen-stable_mswin
		$ sudo ./setup.py install

If you wish, you may run the MMGen test suite to make sure everything's working:

		$ test/test.py

[00]: https://www.dlitz.net/software/pycrypto/
[01]: http://www.voidspace.org.uk/python/modules.shtml#pycrypto
[02x]: http://www.voidspace.org.uk/downloads/pycrypto26/pycrypto-2.6.win32-py2.7.exe)
[02]: https://pypi.python.org/pypi/pycrypto
[02sc]: https://pypi.python.org/packages/60/db/645aa9af249f059cc3a368b118de33889219e0362141e75d4eaf6f80f163/pycrypto-2.6.1.tar.gz#md5=55a61a054aa66812daf5161a0d5d7eda
[03]: https://pypi.python.org/pypi/ecdsa
[03sc]: https://pypi.python.org/packages/f9/e5/99ebb176e47f150ac115ffeda5fedb6a3dbb3c00c74a59fd84ddf12f5857/ecdsa-0.13.tar.gz#md5=1f60eda9cb5c46722856db41a3ae6670
[04]: https://pypi.python.org/pypi/bitcoin-python/0.3
[09]: https://www.python.org/ftp/python/2.7.12/python-2.7.12.msi
[08]: Editing-the-user-path-in-Windows
[07]: https://pypi.python.org/pypi/scrypt/
[07exe]: https://pypi.python.org/packages/b7/4b/b11eac2aa846231ade35f323e7ad5c98f3c5f77c3b6b2ca33e24afe9518c/scrypt-0.8.0.win32-py2.7.exe#md5=db04ef2223c0594e4429698744690d99
[07exe64]: https://pypi.python.org/packages/3e/b8/e09f4f557ce21459a691d8bf3072affac31379941586229f857788b2034a/scrypt-0.8.0.win-amd64-py2.7.exe#md5=f5faeecfcd9be3412a6d10ec2e5a373b
[07sc]: https://pypi.python.org/packages/af/82/44b030646b9de44ba5a5c7e87b0419a4d44318ba18468f5292b9c16737ac/scrypt-0.8.0.tar.gz#md5=0704e59cc3afb3845c27bb3827baeea9
[06sc]: https://www.openssl.org/source/openssl-1.0.2j.tar.gz
[06x]: https://www.openssl.org/source/openssl-1.1.0c.tar.gz
[05]: http://www.openssl.org/source/
[10]: https://github.com/mmgen/mmgen/archive/master.zip
[10b]: https://github.com/mmgen/mmgen/archive/stable_mswin.zip
[11]: http://slproweb.com/download/Win32OpenSSL-1_0_1f.exe
[12]: http://www.openssl.org/related/binaries.html
[13]: Getting-Started-with-MMGen
[14]: https://pypi.python.org/pypi/colorama
[14sc]: https://pypi.python.org/packages/f0/d0/21c6449df0ca9da74859edc40208b3a57df9aca7323118c913e58d442030/colorama-0.3.7.tar.gz#md5=349d2b02618d3d39e5c6aede36fe3c1a
[20]: https://github.com/mmgen/MMGenLive
