	  MMGEN-REGTEST: Coin daemon regression test mode setup and operations for the MMGen suite
	  USAGE:         mmgen-regtest [opts] <command>
	  OPTIONS:
	  -h, --help          Print this help message
	      --longhelp      Print help message for long options (common options)
	  -e, --empty         Don't fund Bob and Alice's wallets on setup
	  -n, --setup-no-stop-daemon  Don't stop daemon after setup is finished
	  -q, --quiet         Produce quieter output
	  -v, --verbose       Produce more verbose output


	                           AVAILABLE COMMANDS

	    setup           - set up Bob and Alice regtest mode
	    stop            - stop the regtest coin daemon
	    bob             - switch to Bob's wallet, starting daemon if necessary
	    alice           - switch to Alice's wallet, starting daemon if necessary
	    miner           - switch to Miner's wallet, starting daemon if necessary
	    user            - show current user
	    generate N      - mine N blocks (defaults to 1)
	    send ADDR AMT   - send amount AMT of miner funds to address ADDR
	    state           - show current state of daemon (ready, busy, or stopped)
	    balances        - get Bob and Alice's balances
	    mempool         - show transaction IDs in mempool
	    cli             - execute an RPC call with supplied arguments


	  MMGEN v0.12.1                  June 2020                    MMGEN-REGTEST(1)
