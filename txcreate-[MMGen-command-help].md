	  MMGEN-TXCREATE: Create a transaction with outputs to specified coin or MMGen addresses
	  USAGE:          mmgen-txcreate [opts]  <addr,amt> ... [change addr] [addr file] ...
	  OPTIONS:
	  -h, --help            Print this help message
	      --longhelp        Print help message for long options (common options)
	  -a, --tx-fee-adj   f  Adjust transaction fee by factor 'f' (see below)
	  -B, --no-blank        Don't blank screen before displaying unspent outputs
	  -c, --comment-file f  Source the transaction's comment from file 'f'
	  -C, --tx-confs     c  Desired number of confirmations (default: 3)
	  -d, --outdir       d  Specify an alternate directory 'd' for output
	  -D, --contract-data D Path to hex-encoded contract data (ETH only)
	  -E, --fee-estimate-mode M Specify the network fee estimate mode.  Choices:
	                        'conservative','economical'.  Default: 'conservative'
	  -f, --tx-fee       f  Transaction fee, as a decimal BTC amount or as
	                        satoshis per byte (an integer followed by s).
	                        See FEE SPECIFICATION below.  If omitted, fee will be
	                        calculated using network fee estimation.
	  -g, --tx-gas       g  Specify start gas amount in Wei (ETH only)
	  -i, --info            Display unspent outputs and exit
	  -I, --inputs       i  Specify transaction inputs (comma-separated list of
	                        MMGen IDs or coin addresses).  Note that ALL unspent
	                        outputs associated with each address will be included.
	  -L, --locktime     t  Lock time (block height or unix seconds) (default: 0)
	  -m, --minconf      n  Minimum number of confirmations required to spend
	                        outputs (default: 1)
	  -q, --quiet           Suppress warnings; overwrite files without prompting
	  -r, --rbf             Make transaction BIP 125 replaceable (replace-by-fee)
	  -v, --verbose         Produce more verbose output
	  -V, --vsize-adj    f  Adjust transaction's estimated vsize by factor 'f'
	  -y, --yes             Answer 'yes' to prompts, suppress non-essential output
	  -X, --cached-balances Use cached balances (Ethereum only)


	  The transaction's outputs are specified on the command line, while its inputs
	  are chosen from a list of the user's unspent outputs via an interactive menu.

	  If the transaction fee is not specified on the command line (see FEE
	  SPECIFICATION below), it will be calculated dynamically using network fee
	  estimation for the default (or user-specified) number of confirmations.
	  If network fee estimation fails, the user will be prompted for a fee.

	  Network-estimated fees will be multiplied by the value of '--tx-fee-adj',
	  if specified.

	  Ages of transactions are approximate based on an average block discovery
	  interval of one per 582 seconds.

	  All addresses on the command line can be either Bitcoin addresses or MMGen
	  addresses of the form <seed ID>:<index>.

	  To send the value of all inputs (minus TX fee) to a single output, specify
	  one address with no amount on the command line.

	  FEE SPECIFICATION: Transaction fees, both on the command line and at the
	  interactive prompt, may be specified as either absolute BTC amounts, using
	  a plain decimal number, or as satoshis per byte, using an integer followed by
	  's', for satoshi.

	  MMGEN v0.12.1                  June 2020                   MMGEN-TXCREATE(1)
