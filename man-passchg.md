	  MMGEN-PASSCHG:  Change the passphrase, hash preset or label of an MMGen wallet
	  USAGE:          mmgen-passchg [opts] [infile]
	  OPTIONS:
	    -h, --help            Print this help message
	        --longhelp        Print help message for long options (common options)
	    -d, --outdir       d  Output files to directory 'd' instead of working dir
	    -e, --echo-passphrase Echo passphrases and other user input to screen
	    -f, --force-update    Force update of wallet even if nothing has changed
	    -i, --in-fmt       f  Input from wallet format 'f' (see FMT CODES below)
	    -H, --hidden-incog-input-params f,o  Read hidden incognito data from file
	                          'f' at offset 'o' (comma-separated)
	    -O, --old-incog-fmt   Specify old-format incognito input
	    -k, --keep-passphrase Reuse passphrase of input wallet for output wallet
	    -K, --keep-hash-preset Reuse hash preset of input wallet for output wallet
	    -l, --seed-len     l  Specify wallet seed length of 'l' bits.  This option
	                          is required only for brainwallet and incognito inputs
	                          with non-standard (< 256-bit) seed lengths.
	    -L, --label        l  Specify a label 'l' for output wallet
	    -m, --keep-label      Reuse label of input wallet for output wallet
	    -p, --hash-preset  p  Use the scrypt hash parameters defined by preset 'p'
	                          for password hashing (default: '3')
	    -z, --show-hash-presets Show information on available hash presets
	    -P, --passwd-file  f  Get wallet passphrase from file 'f'
	    -q, --quiet           Produce quieter output; suppress some warnings
	    -r, --usr-randchars n Get 'n' characters of additional randomness from user
	                          (min=10, max=80, default=30)
	    -S, --stdout          Write wallet data to stdout instead of file
	    -v, --verbose         Produce more verbose output

	  For passphrases all combinations of whitespace are equal and leading and
	  trailing space is ignored.  This permits reading passphrase or brainwallet
	  data from a multi-line file with free spacing and indentation.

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

	  MMGEN v0.8.9                   December 2016                MMGEN-PASSCHG(1)
