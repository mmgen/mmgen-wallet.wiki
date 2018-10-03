	  MMGEN-SPLIT:  Split funds in a MMGen wallet after a chain fork using a
	                timelocked transaction
	  USAGE:        mmgen-split [opts] [output addr1] [output addr2]
	  OPTIONS:
	  -h, --help           Print this help message
	      --longhelp       Print help message for long options (common options)
	  -f, --tx-fees      f The transaction fees for each chain (comma-separated)
	  -c, --other-coin   c The coin symbol of the other chain (default: B2X)
	  -B, --no-blank       Don't blank screen before displaying unspent outputs
	  -d, --outdir       d Specify an alternate directory 'd' for output
	  -m, --minconf      n Minimum number of confirmations required to spend
	                       outputs (default: 1)
	  -q, --quiet          Suppress warnings; overwrite files without prompting
	  -r, --rbf            Make transaction BIP 125 replaceable (replace-by-fee)
	  -v, --verbose        Produce more verbose output
	  -y, --yes            Answer 'yes' to prompts, suppress non-essential output
	  -R, --rpc-host2    h Host the other coin daemon is running on (default: none)
	  -L, --locktime     t Lock time (block height or unix seconds)
	                       (default: current block height)


	  This command creates two transactions: one (with the timelock) to be broadcast
	  on the long chain and one on the short chain after a replayable chain fork.
	  Only MMGen addresses may be spent to.

	  The command must be run on the longest chain.  The user is reponsible for
	  ensuring that the current chain is the longest.  The other chain is specified
	  on the command line, or it defaults to the most recent replayable fork of the
	  current chain.

	  For the split to have a reasonable chance of succeeding, the long chain should
	  be well ahead of the short one (by more than 20 blocks or so) and transactions
	  should have a good chance of confirming quickly on both chains.  For this
	  larger than normal fees may be required.  Fees may be specified on the command
	  line, or network fee estimation may be used.

	  If the split fails (i.e. the long-chain TX is broadcast and confirmed on the
	  short chain), no funds are lost.  A new split attempt can be made with the
	  long-chain transaction's output as an input for the new split transaction.
	  This process can be repeated as necessary until the split succeeds.

	  IMPORTANT: Timelock replay protection offers NO PROTECTION against reorg
	  attacks on the majority chain or reorg attacks on the minority chain if the
	  minority chain is ahead of the timelock.  If the reorg'd minority chain is
	  behind the timelock, protection is contingent on getting the non-timelocked
	  transaction reconfirmed before the timelock expires. Use at your own risk.

	  MMGEN v0.9.8                   May 2018                       MMGEN-SPLIT(1)
