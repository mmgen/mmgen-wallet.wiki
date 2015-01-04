    MMGEN-PASSCHG:  Change the passphrase, hash preset or label of an MMGen
                    deterministic wallet
    USAGE:          mmgen-passchg [opts] [filename]
    OPTIONS:
      -h, --help                Print this help message
      -d, --outdir            d Specify an alternate directory 'd' for output
      -H, --show-hash-presets   Show information on available hash presets
      -k, --keep-old-passphrase Keep old passphrase (use when changing hash
                                strength or label only)
      -L, --label             l Change the wallet's label to 'l'
      -p, --hash-preset       p Change scrypt.hash() parameters to preset 'p'
                                (default: '3')
      -P, --passwd-file       f Get new MMGen wallet passphrase from file 'f'
      -r, --usr-randchars     n Get 'n' characters of additional randomness from
                                user (min=10, max=80)
      -q, --quiet               Suppress warnings; overwrite files without
                                prompting
      -v, --verbose             Produce more verbose output

    NOTE: The key ID will change if either the passphrase or hash preset are
          changed

    MMGEN v0.7.9                   January 2015                 MMGEN-PASSCHG(1)
