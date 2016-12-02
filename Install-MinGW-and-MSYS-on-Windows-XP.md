MinGW (Minimal GNU for Windows) provides the gcc compiler and related tools for
compiling source code into Windows binaries.  MSYS provides a Unix-like
environment with basic Unix shell commands.  MinGW and MSYS are part of the same
project and are designed to be used together.

Complete hypertexted lists of the required MinGW and MSYS archive files are
provided below for convenient downloading.  Save the archives into two separate
temporary directories (`mingw` and `msys`, for example).

These lists were checked and known to work at the time of this writing (November
2016).  More recent versions of the files are available in the [MinGW
repository][01], and an auto-installer can be found there as well.  However,
these instructions are designed to work on an offline computer, for which the
auto-installer cannot be used.

> * [MinGW archive list][02]
> * [MSYS archive list][03]

Unpack the basic-bsdtar archive (in the MinGW archives) and copy the executable
`basic-bsdtar.exe` to your path (e.g. `C:\windows\system32`).

From the DOS prompt (i.e. “Command Line”), create the two base directories and
move to the first of them:

		> mkdir C:\mingw
		> mkdir C:\msys
		> cd C:\mingw

Unpack all the MinGW archives (except basic-bsdtar) by executing the following
command for each archive:

		> basic-bsdtar.exe -xf <path to MinGW archives>/<archive name>

Now move the MSYS base directory:

		> cd C:\msys

and unpack each MSYS archive in the same way:

		> basic-bsdtar.exe -xf <path to MSYS archives>/<archive name>

Add `C:\mingw\bin` to your user path.  Consult [this page][05] for instructions
on how to do that.

Close the command prompt window and open a new one. Launch the MSYS shell with
the command `C:\msys\bin\bash.exe --login`.  You'll now be in the home
directory of your MSYS environment.

To avoid having to type this command by hand each time you enter MSYS, you're
advised to create a launcher icon.  Copy the “Command Prompt” icon, rename the
copy to “MSYS”, right click on the icon, and add the above command to the end of
the existing command line after a space.

Note: At this point you must install a [text editor][00] before continuing
with your installation.

Using your text editor within MSYS, create the file `/etc/fstab` with a
single line: `c:/mingw /mingw`. Execute the command `mount /mingw`

If you're new to Unix, you're advised to learn [a few basic Unix commands][04].

[00]: A-word-on-text-editors
[01]: http://sourceforge.net/projects/mingw/files/
[02]: Required-MinGW-Archives
[03]: Required-MSYS-Archives
[04]: Unix-commands-and-environment
[05]: Editing-the-user-path-in-Windows
