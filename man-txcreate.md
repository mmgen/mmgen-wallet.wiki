	  MMGEN-TXCREATE:  Create a transaction with outputs to specified Bitcoin or MMGen addresses
	  USAGE:           mmgen-txcreate [opts]  <addr,amt> ... [change addr] [addr file] ...
	  OPTIONS:
	    -h, --help            Print this help message
	        --longhelp        Print help message for long options (common options)
	    -a, --tx-fee-adj    f Adjust transaction fee by factor 'f' (see below)
	    -B, --no-blank        Don't blank screen before displaying unspent outputs
	    -c, --comment-file  f Source the transaction's comment from file 'f'
	    -C, --tx-confs      c Desired number of confirmations (default: 3)
	    -d, --outdir        d Specify an alternate directory 'd' for output
	    -f, --tx-fee        f Transaction fee (default: 0.0003 BTC (but see below))
	    -m, --minconf       n Minimum number of confirmations required to spend outputs (default: 1)
	    -i, --info            Display unspent outputs and exit
	    -q, --quiet           Suppress warnings; overwrite files without prompting
	    -v, --verbose         Produce more verbose output

	  The transaction's outputs are specified on the command line, while its inputs
	  are chosen from a list of the user's unpent outputs via an interactive menu.

	  If the transaction fee is not specified by the user, it will be calculated
	  using bitcoind's "estimatefee" function for the default (or user-specified)
	  number of confirmations.  If "estimatefee" fails, the global default fee of
	  0.0003 BTC will be used.

	  Dynamic fees will be multiplied by the value of '--tx-fee-adj', if specified.

	  Ages of transactions are approximate based on an average block discovery
	  interval of 9 minutes.

	  All addresses on the command line can be either Bitcoin addresses or MMGen
	  addresses of the form <seed ID>:<index>.

	  To send the value of all inputs (minus TX fee) to a single output, specify
	  one address with no amount on the command line.

	  MMGEN v0.9.0                   December 2016               MMGEN-TXCREATE(1)
