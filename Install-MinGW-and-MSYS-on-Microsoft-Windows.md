MinGW (Minimal GNU for Windows) provides the gcc compiler and related tools for
compiling source code into Windows binaries.  MSYS provides a Unix-like
environment with basic Unix shell commands.  MinGW and MSYS are part of the same
project and are designed to be used together.

Complete hypertexed lists of the required MinGW and MSYS archive files are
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

From the DOS prompt (a.k.a “Power Shell” or “Command Line”), create the two
base directories and move to the first of them:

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

To avoid having to launch your MSYS shell like this each time, you're advised to
copy the “PowerShell” icon, rename the copy to “MSYS”, right click on the icon,
and add the shell launch command to the end of the command line after a space.

Note: At this point you should install a [text editor][00] before proceeding
further with your installation.

Run the command `mount c:/mingw /mingw` to include your MinGW installation in
the MSYS tree.  So you won't have to run this command every time you log in to
MSYS, open the file `/etc/fstab` in your text editor and add the line `c:/mingw
/mingw` (if it's not already there).

#### Unix commands and environment:

If you're new to Unix, you should learn a few key commands:

| Command | Action                                                  |
|:--------|:--------------------------------------------------------|
| `ls`    | view directory contents (`ls -l` for a long view)       |
| `rm`    | remove files (`rm -r` to remove entire directory trees) |
| `rmdir` | remove an empty directory                               |
| `cp`    | copy a file (`cp -a` to copy directory trees)           |
| `mv`    | move a file or directory                                |
| `cat`   | output a file to screen                                 |
| `less`  | view a file page-by-page, with scrollback               |

Command help texts can be accessed with the `--help` switch.  Directories are
separated by `/`, not `\`.  The root of the filesystem is `/`.  Drive letter
`C:` is expressed as `/c/`.

Environmental variables may be viewed with the `env` command.  Individual
variables may be viewed like this:

		$ echo $PATH

and set like this:

		$ PATH=$PATH:/home/<username>/bin

Sometimes variables must be exported to be visible to called programs:

		$ export PATH

[00]: A-word-on-text-editors
[01]: http://sourceforge.net/projects/mingw/files/
[02]: Required-MinGW-Archives
[03]: Required-MSYS-Archives
[05]: Editing-the-user-path-in-Windows
