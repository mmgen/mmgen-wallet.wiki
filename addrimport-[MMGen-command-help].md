	  MMGEN-ADDRIMPORT: Import addresses into an MMGen tracking wallet
	  USAGE:            mmgen-addrimport [opts] [mmgen address file]
	  OPTIONS:
	  -h, --help         Print this help message
	      --longhelp     Print help message for long options (common options)
	  -a, --address a    Import the single coin address 'a'
	  -b, --batch        Import all addresses in one RPC call
	  -l, --addrlist     Address source is a flat list of non-MMGen coin addresses
	  -k, --keyaddr-file Address source is a key-address file
	  -q, --quiet        Suppress warnings
	  -r, --rescan       Rescan the blockchain.  Required if address to import is
	                     in the blockchain and has a balance.  Rescanning is slow.
	  -t, --token-addr A Import addresses for ERC20 token with address 'A'


	  This command can also be used to update the comment fields of addresses
	  already in the tracking wallet.

	  The --batch and --rescan options cannot be used together.

	  MMGEN v13.0.1                  January 2022              MMGEN-ADDRIMPORT(1)
