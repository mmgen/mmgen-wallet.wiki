    MMGEN-WALLETGEN:  Generate an MMGen deterministic wallet
    USAGE:            mmgen-walletgen [opts] [infile]
    OPTIONS:
      -h, --help                 Print this help message
      -d, --outdir            d  Specify an alternate directory 'd' for output
      -e, --echo-passphrase      Print passphrase to screen when typing it
      -H, --show-hash-presets    Show information on available hash presets
      -l, --seed-len          n  Create seed of length 'n'. Options: 128,192,256
                                 (default: 256)
      -L, --label             l  Label to identify this wallet (32 chars max.
                                 Allowed symbols: A-Z, a-z, 0-9, " ", "_", ".")
      -p, --hash-preset       p  Use scrypt.hash() parameters from preset 'p'
                                 (default: '3')
      -P, --passwd-file       f  Get MMGen wallet passphrase from file 'f'
      -q, --quiet                Produce quieter output; overwrite files without
                                 prompting
      -r, --usr-randchars     n  Get 'n' characters of additional randomness from
                                 user (min=10, max=80)
      -v, --verbose              Produce more verbose output

      -b, --from-brain       l,p Generate wallet from a user-created passphrase,
                                 i.e. a "brainwallet", using seed length 'l' and
                                 hash preset 'p' (comma-separated)
      -g, --from-incog           Generate wallet from an incognito-format wallet
      -G, --from-incog-hidden    f,o,l  Generate keys from incognito data in file
                                 'f' at offset 'o', with seed length of 'l'
      -o, --old-incog-fmt        Use old (pre-0.7.8) incog format
      -m, --from-mnemonic        Generate wallet from an Electrum-like mnemonic
      -s, --from-seed            Generate wallet from a seed in .mmseed format

    By default (i.e. when invoked without any of the '--from-<what>' options),
    mmgen-walletgen generates a wallet based on a random seed.

    Data for the --from-<what> options will be taken from <infile> if <infile>
    is specified.  Otherwise, the user will be prompted to enter the data.

    For passphrases all combinations of whitespace are equal, and leading and
    trailing space are ignored.  This permits reading passphrase data from a
    multi-line file with free spacing and indentation.  This is particularly
    convenient for long brainwallet passphrases, for example.

    Since good randomness is particularly important when generating wallets,
    the '--usr-randchars' option is turned on by default to gather additional
    entropy from the user.  If you fully trust your OS's random number gener-
    ator and wish to disable this option, specify '-r0' on the command line.

    BRAINWALLET NOTE:

    As brainwallets require especially strong hashing to thwart dictionary
    attacks, the brainwallet hash preset must be specified by the user, using
    the 'p' parameter of the '--from-brain' option.  This preset should be
    stronger than the one used for hashing the seed (i.e. the default value or
    the one specified in the '--hash-preset' option).

    The '--from-brain' option also requires the user to specify a seed length
    (the 'l' parameter), which overrides both the default and any one given in
    the '--seed-len' option.

    For a brainwallet passphrase to always generate the same keys and
    addresses, the same 'l' and 'p' parameters to '--from-brain' must be used
    in all future invocations with that passphrase.

    MMGEN v0.7.9                   January 2015               MMGEN-WALLETGEN(1)
