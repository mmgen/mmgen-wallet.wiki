	  MMGEN-KEYGEN:  Generate a range or list of secret keys from an MMGen wallet,
	                  mnemonic, seed or brainwallet
	  USAGE:         mmgen-keygen [opts] [seed source] <index list or range(s)>
	  OPTIONS:
	  -h, --help            Print this help message
	      --longhelp        Print help message for long options (common options)
	  -A, --no-addresses    Print only secret keys, no addresses
	  -c, --print-checksum  Print address list checksum and exit
	  -d, --outdir       d  Output files to directory 'd' instead of working dir
	  -e, --echo-passphrase Echo passphrase or mnemonic to screen upon entry
	  -E, --use-internal-ed25519-mod  Use (slow) internal ed25519 module for Monero
	                        address generation, even if ed25519ll is installed
	  -i, --in-fmt       f  Input is from wallet format 'f' (see FMT CODES below)
	  -H, --hidden-incog-input-params f,o  Read hidden incognito data from file
	                        'f' at offset 'o' (comma-separated)
	  -O, --old-incog-fmt   Specify old-format incognito input
	  -K, --key-generator m Use method 'm' for public key generation
	                        Options: 1:python-ecdsa 2:secp256k1 (default: 2)
	  -l, --seed-len     l  Specify wallet seed length of 'l' bits.  This option
	                        is required only for brainwallet and incognito inputs
	                        with non-standard (< 256-bit) seed lengths
	  -p, --hash-preset  p  Use the scrypt hash parameters defined by preset 'p'
	                        for password hashing (default: '3')
	  -z, --show-hash-presets Show information on available hash presets
	  -P, --passwd-file  f  Get wallet passphrase from file 'f'
	  -q, --quiet           Produce quieter output; suppress some warnings
	  -r, --usr-randchars n Get 'n' characters of additional randomness from user
	                        (min=10, max=80, default=30)
	  -S, --stdout          Print keys to stdout
	  -t, --type t          Choose address type. Options: see ADDRESS TYPES below
	                        (default: 'L' or 'legacy')
	  -v, --verbose         Produce more verbose output
	  -x, --b16             Print secret keys in hexadecimal too


	                             NOTES FOR THIS COMMAND

	  Address indexes are given as a comma-separated list and/or hyphen-separated
	  range(s).

	  By default, both addresses and secret keys are generated.

	  If available, the secp256k1 library will be used for address generation.

	  ADDRESS TYPES:
	    'C','compressed'  - Compressed P2PKH address
	    'B','bech32'      - Native Segwit (Bech32) address
	    'E','ethereum'    - Ethereum address
	    'M','monero'      - Monero address
	    'L','legacy'      - Legacy uncompressed address
	    'S','segwit'      - Segwit P2SH-P2WPKH address
	    'Z','zcash_z'     - Zcash z-address


	                        NOTES FOR ALL GENERATOR COMMANDS

	  For passphrases all combinations of whitespace are equal and leading and
	  trailing space is ignored.  This permits reading passphrase or brainwallet
	  data from a multi-line file with free spacing and indentation.

	  BRAINWALLET NOTE:

	  To thwart dictionary attacks, it's recommended to use a strong hash preset
	  with brainwallets.  For a brainwallet passphrase to generate the correct
	  seed, the same seed length and hash preset parameters must always be used.

	  FMT CODES:
	    Format             FileExt   Valid codes
	    ------             -------   -----------
	    Brainwallet        .mmbrain  mmbrain,brainwallet,brain,bw,b
	    HexSeedFile        .mmhex    seedhex,hexseed,hex,mmhex
	    IncogWallet        .mmincog  mmincog,incog,icg,i
	    IncogWalletHex     .mmincox  mmincox,incox,incog_hex,xincog,ix,xi
	    IncogWalletHidden  None      incog_hidden,hincog,ih,hi
	    Mnemonic           .mmwords  mmwords,words,mnemonic,mnem,mn,m
	    SeedFile           .mmseed   mmseed,seed,s
	    Wallet             .mmdat    wallet,w

	  MMGEN v0.9.8                   May 2018                      MMGEN-KEYGEN(1)
