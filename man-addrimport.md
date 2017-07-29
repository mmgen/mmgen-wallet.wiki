	  MMGEN-ADDRIMPORT:  Import addresses (both MMGen and non-MMGen) into an MMGen
	                     tracking wallet
	  USAGE:             mmgen-addrimport [opts] [mmgen address file]
	  OPTIONS:
	    -h, --help         Print this help message
	        --longhelp     Print help message for long options (common options)
	    -a, --address a    Import the single Bitcoin address 'a'
	    -b, --batch        Import all addresses in one RPC call.
	    -l, --addrlist     Address source is a flat list of (non-MMGen) Bitcoin addresses
	    -k, --keyaddr-file Address source is a key-address file
	    -q, --quiet        Suppress warnings
	    -r, --rescan       Rescan the blockchain.  Required if address to import is
	                       on the blockchain and has a balance.  Rescanning is slow.
	    -t, --test         Simulate operation; don't actually import addresses

	  This command can also be used to update the comment fields of addresses already
	  in the tracking wallet.

	  The --batch and --rescan options cannot be used together.

	  MMGEN v0.9.2                   July 2017                 MMGEN-ADDRIMPORT(1)
