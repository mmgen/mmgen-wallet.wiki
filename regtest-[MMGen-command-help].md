	  MMGEN-REGTEST:  Coin daemon regression test mode setup and operations for the MMGen suite
	  USAGE:          mmgen-regtest [opts] <command>
	  OPTIONS:
	  -h, --help          Print this help message
	      --longhelp      Print help message for long options (common options)
	  -e, --empty         Don't fund Bob and Alice's wallets on setup
	  -n, --setup-no-stop-daemon  Don't stop daemon after setup is finished
	  -q, --quiet         Produce quieter output
	  -v, --verbose       Produce more verbose output


	                           AVAILABLE COMMANDS

	    setup           - set up system for regtest operation with MMGen
	    fork COIN       - create a fork of coin COIN
	    stop            - stop the regtest coin daemon
	    bob             - switch to Bob's wallet, starting daemon if necessary
	    alice           - switch to Alice's wallet, starting daemon if necessary
	    user            - show current user
	    generate N      - mine n blocks (defaults to 1)
	    send ADDR AMT   - send amount AMT of miner funds to address ADDR
	    test_daemon     - test whether daemon is running
	    get_balances    - get balances of Bob and Alice
	    show_mempool    - show transaction IDs in mempool
	    cli [arguments] - execute an RPC call with arguments

	  MMGEN v0.9.8                   May 2018                     MMGEN-REGTEST(1)
