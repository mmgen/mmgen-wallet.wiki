The text file editors that come with Windows, “edit” and “notepad”, are
unsuitable for editing files in an MSYS environment for many reasons, but above
all because they can’t handle Unix line endings.  So it’s imperative you install
a Unix-capable text editor such as Nano or Vim.

[Nano][00] is an easy-to-use editor designed for less experienced users.  It’s
available [here][04] as a precompiled Windows binary.  Just extract `nano.exe`
and `cygwin1.dll` from the archive and copy them to `C:\windows` or some other
location on your execution path.

A better choice for more advanced users is [Vim][01], a full-featured editor
with syntax highlighting capability.  A Windows installer for the gui-enabled
Vim can be found [here][05].  This version is much more complete than the one
included in the MinGW-64 team’s MSYS installation.  For help with basic Vim
commands, consult the [Vim primer][11].

After installing Vim, you should add its executable path
`C:\Program Files\Vim\vim80` (this may be different for your version)
to your PATH variable.  Editing user paths is explained [here][06].

[00]: http://www.nano-editor.org/
[01]: http://www.vim.org/
[04]: https://www.nano-editor.org/dist/v1.0/NT/nano-1.0.9.zip
[05]: http://www.vim.org/download.php
[06]: Editing-the-user-path-in-Windows
[11]: https://github.com/mmgen/MMGenLive/wiki/README.Vim
