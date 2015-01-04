    MMGEN-TXCREATE:  Create a BTC transaction with outputs to specified addresses
    USAGE:           mmgen-txcreate [opts]  <addr,amt> ... [change addr] [addr file] ...
    OPTIONS:
      -h, --help            Print this help message
      -c, --comment-file  f Source the transaction's comment from file 'f'
      -d, --outdir        d Specify an alternate directory 'd' for output
      -e, --echo-passphrase Print passphrase to screen when typing it
      -f, --tx-fee        f Transaction fee (default: 0.00005 BTC)
      -i, --info            Display unspent outputs and exit
      -q, --quiet           Suppress warnings; overwrite files without
                            prompting
      -v, --verbose         Produce more verbose output

    Transaction inputs are chosen from a list of the user's unpent outputs
    via an interactive menu.

    Ages of transactions are approximate based on an average block creation
    interval of 8.5 minutes.

    Addresses on the command line can be Bitcoin addresses or MMGen addresses
    of the form <seed ID>:<number>.

    To send all inputs (minus TX fee) to a single output, specify one address
    with no amount on the command line.

    MMGEN v0.7.9                   January 2015                MMGEN-TXCREATE(1)
