#### mmgen-addrimport --help
    MMGEN-ADDRIMPORT:  Import addresses (both MMGen and non-MMGen) into a bitcoind
                       watching wallet
    USAGE:             mmgen-addrimport [opts] [mmgen address file]
    OPTIONS:
      -h, --help        Print this help message
      -l, --addrlist  f Import the non-mmgen Bitcoin addresses listed in file 'f'
      -q, --quiet       Suppress warnings
      -r, --rescan      Rescan the blockchain.  Required if address to import is
                        on the blockchain and has a balance.  Rescanning is slow.
