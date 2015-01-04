    MMGEN-WALLETCHK:  Check integrity of an MMGen deterministic wallet, display
                      its information, and export seed and mnemonic data.
    USAGE:            mmgen-walletchk [opts] [filename]
    OPTIONS:
      -h, --help             Print this help message
      -d, --outdir        d  Specify an alternate directory 'd' for output
      -e, --echo-passphrase  Print passphrase to screen when typing it
      -P, --passwd-file   f  Get MMGen wallet passphrase from file 'f'
      -q, --quiet            Suppress warnings; overwrite files without prompting
      -r, --usr-randchars  n Get 'n' characters of additional randomness from
                             user (min=10, max=80)
      -S, --stdout           Print seed or mnemonic data to standard output
      -v, --verbose          Produce more verbose output
      -g, --export-incog     Export wallet to incognito format
      -X, --export-incog-hex Export wallet to incognito hexadecimal format
      -G, --export-incog-hidden f,o  Hide incognito data in existing file 'f'
                             at offset 'o' (comma-separated)
      -o, --old-incog-fmt    Use old (pre-0.7.8) incog format
      -m, --export-mnemonic  Export the wallet's mnemonic to file
      -s, --export-seed      Export the wallet's seed to file

    Since good randomness is particularly important for incognito wallets,
    the '--usr-randchars' option is turned on by default to gather additional
    entropy from the user when one of the '--export-incog*' options is
    selected.  If you fully trust your OS's random number generator and wish
    to disable this option, then specify '-r0' on the command line.

    MMGEN v0.7.9                   January 2015               MMGEN-WALLETCHK(1)
