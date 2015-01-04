    MMGEN-KEYGEN:  Generate a range or list of keys from an MMGen wallet,
                    mnemonic, seed or password
    USAGE:         mmgen-keygen [opts] [infile] <address range or list>
    OPTIONS:
      -h, --help              Print this help message
      -A, --no-addresses      Print only secret keys, no addresses
      -d, --outdir        d   Specify an alternate directory 'd' for output
      -c, --save-checksum     Save address list checksum to file
      -e, --echo-passphrase   Echo passphrase or mnemonic to screen upon entry
      -H, --show-hash-presets Show information on available hash presets
      -K, --no-keyconv        Force use of internal libraries for address gener-
                              ation, even if 'keyconv' is available
      -l, --seed-len      N   Length of seed.  Options: 128, 192, 256
                              (default: 256)
      -p, --hash-preset   p   Use scrypt.hash() parameters from preset 'p' when
                              hashing password (default: '3')
      -P, --passwd-file   f   Get MMGen wallet passphrase from file 'f'
      -q, --quiet             Suppress warnings; overwrite files without
                              prompting
      -S, --stdout            Print keys to stdout
      -v, --verbose           Produce more verbose output
      -x, --b16               Print secret keys in hexadecimal too

      -b, --from-brain   l,p  Generate keys from a user-created password,
                              i.e. a "brainwallet", using seed length 'l' and
                              hash preset 'p' (comma-separated)
      -g, --from-incog        Generate keys from an incognito wallet
      -X, --from-incog-hex    Generate keys from incognito hexadecimal wallet
      -G, --from-incog-hidden f,o,l Generate keys from incognito data in file
                              'f' at offset 'o', with seed length of 'l'
      -o, --old-incog-fmt     Use old (pre-0.7.8) incog format
      -m, --from-mnemonic     Generate keys from an electrum-like mnemonic
      -s, --from-seed         Generate keys from a seed in .mmseed format

    Addresses are given in a comma-separated list.  Hyphen-separated ranges are
    also allowed.

    By default, both addresses and secret keys are generated.

    If available, the external 'keyconv' program will be used for address
    generation.

    Data for the --from-<what> options will be taken from <infile> if <infile>
    is specified.  Otherwise, the user will be prompted to enter the data.

    For passphrases all combinations of whitespace are equal, and leading and
    trailing space are ignored.  This permits reading passphrase data from a
    multi-line file with free spacing and indentation.  This is particularly
    convenient for long brainwallet passphrases, for example.

    BRAINWALLET NOTE:

    As brainwallets require especially strong hashing to thwart dictionary
    attacks, the brainwallet hash preset must be specified by the user, using
    the 'p' parameter of the '--from-brain' option

    The '--from-brain' option also requires the user to specify a seed length
    (the 'l' parameter)

    For a brainwallet passphrase to always generate the same keys and addresses,
    the same 'l' and 'p' parameters to '--from-brain' must be used in all future
    invocations with that passphrase

    MMGEN v0.7.9                   January 2015                  MMGEN-KEYGEN(1)
