	  MMGEN-ADDRIMPORT:  Import addresses (both MMGen and non-MMGen) into a bitcoind
	                     tracking wallet
	  USAGE:             mmgen-addrimport [opts] [mmgen address file]
	  OPTIONS:
	    -h, --help         Print this help message
	    -b, --batch        Batch mode.  Import all addresses in one RPC call
	    -l, --addrlist     Address source is a flat list of addresses
	    -k, --keyaddr-file Address source is a key-address file
	    -q, --quiet        Suppress warnings
	    -r, --rescan       Rescan the blockchain.  Required if address to import is
	                       on the blockchain and has a balance.  Rescanning is slow.
	    -t, --test         Simulate operation; don't actually import addresses

	  This command can also be used to update the comment fields of addresses already
	  in the tracking wallet.

	  MMGEN v0.8.5                   August 2016               MMGEN-ADDRIMPORT(1)
