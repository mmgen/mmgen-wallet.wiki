	  MMGEN-XMRWALLET: Perform various Monero wallet operations for addresses
	                   in an MMGen XMR key-address file
	  USAGE:           mmgen-xmrwallet [opts] create   <xmr_keyaddrfile> [wallets]
	                   mmgen-xmrwallet [opts] sync     <xmr_keyaddrfile> [wallets]
	                   mmgen-xmrwallet [opts] transfer <xmr_keyaddrfile> <transfer_spec>
	                   mmgen-xmrwallet [opts] sweep    <xmr_keyaddrfile> <sweep_spec>
	                   mmgen-xmrwallet [opts] relay    <TX_file>
	  OPTIONS:
	  -h, --help                       Print this help message
	      --longhelp                   Print help message for long options (common
	                                   options)
	  -b, --rescan-blockchain          Rescan the blockchain if wallet fails to sync
	  -d, --outdir D                   Save transaction files to directory 'D'
	                                   instead of the working directory
	  -D, --daemon H:P                 Connect to the monerod at HOST:PORT
	  -R, --tx-relay-daemon H:P[:H:P]  Relay transactions via a monerod specified by
	                                   HOST:PORT[:PROXY_HOST:PROXY_PORT]
	  -k, --use-internal-keccak-module Force use of the internal keccak module
	  -p, --hash-preset P              Use scrypt hash preset 'P' for password
	                                   hashing (default: '3')
	  -r, --restore-height H           Scan from height 'H' when creating wallets
	  -R, --do-not-relay               Save transaction to file instead of relaying
	  -s, --no-start-wallet-daemon     Don’t start the wallet daemon at startup
	  -S, --no-stop-wallet-daemon      Don’t stop the wallet daemon at exit
	  -w, --wallet-dir D               Output or operate on wallets in directory 'D'
	                                   instead of the working directory
	  -H, --wallet-rpc-host host       Wallet RPC hostname (default: 'localhost')
	  -U, --wallet-rpc-user user       Wallet RPC username (default: 'monero')
	  -P, --wallet-rpc-password pass   Wallet RPC password (default: '')


	  All operations require a running Monero daemon.  Unless --daemon is specified,
	  the monerod is assumed to be listening on localhost at the default RPC port.

	  If --tx-relay-daemon is specified, the monerod at HOST:PORT will be used to
	  relay any created transactions.  PROXY_HOST:PROXY_PORT, if specified, may
	  point to a SOCKS proxy, in which case HOST may be a Tor onion address.

	  All communications use the RPC protocol via SSL (HTTPS) or Tor.  RPC over
	  plain HTTP is not supported.


	                              SUPPORTED OPERATIONS

	  create    - create wallet for all or specified addresses in key-address file
	  sync      - sync wallet for all or specified addresses in key-address file
	  transfer  - transfer specified XMR amount to specified address from specified
	              wallet:account
	  sweep     - sweep funds in specified wallet:account to new address in same
	              account or new account in another wallet
	  relay     - relay a transaction from a transaction file created using 'sweep'
	              or 'transfer' with the --do-not-relay option


	                        CREATE AND SYNC OPERATION NOTES

	  These operations take an optional `wallets` argument: one or more address
	  indexes (expressed as a comma-separated list, hyphenated range, or both)
	  in the specified key-address file, each corresponding to a Monero wallet
	  to be created or synced.  If omitted, all wallets are operated upon.


	                            TRANSFER OPERATION NOTES

	  The transfer operation takes a `transfer specifier` arg with the following
	  format:

	      SOURCE:ACCOUNT:ADDRESS,AMOUNT

	  where SOURCE is a wallet number; ACCOUNT the source account index; and ADDRESS
	  and AMOUNT the destination Monero address and XMR amount, respectively.


	                             SWEEP OPERATION NOTES

	  The sweep operation takes a `sweep specifier` arg with the following format:

	      SOURCE:ACCOUNT[,DEST]

	  where SOURCE and DEST are wallet numbers and ACCOUNT an account index.

	  If DEST is omitted, a new address will be created in ACCOUNT of SOURCE and
	  all funds from ACCOUNT of SOURCE will be swept into it.

	  If DEST is included, all funds from ACCOUNT of SOURCE will be swept into a
	  newly created account in DEST, or the last existing account, if requested
	  by the user.

	  The user is prompted before addresses are created or funds are transferred.

	  Note that multiple sweep operations may be required to sweep all the funds
	  in an account.


	                             RELAY OPERATION NOTES

	  By default, transactions are relayed to a monerod running on localhost at the
	  default RPC port.  To relay transactions to a remote or non-default monerod
	  via optional SOCKS proxy, use the --tx-relay-daemon option described above.


	                                    WARNING

	  To avoid exposing your private keys on a network-connected machine, you’re
	  strongly advised to create all transactions offline using the --do-not-relay
	  option.  For this, a monerod with a fully synced blockchain must be running
	  on the offline machine.  The resulting transaction files are then sent using
	  the 'relay' operation.


	                                    EXAMPLES

	  Generate an XMR key-address file with 5 addresses from your default wallet:
	  $ mmgen-keygen --coin=xmr 1-5

	  Create 3 Monero wallets from the key-address file:
	  $ mmgen-xmrwallet create *.akeys.mmenc 1-3

	  After updating the blockchain, sync wallets 1 and 2:
	  $ mmgen-xmrwallet sync *.akeys.mmenc 1,2

	  Sweep all funds from account #0 of wallet 1 to a new address:
	  $ mmgen-xmrwallet sweep *.akeys.mmenc 1:0

	  Same as above, but use a TX relay on the Tor network:
	  $ mmgen-xmrwallet --tx-relay-daemon=abcdefghijklmnop.onion:127.0.0.1:9050 sweep *.akeys.mmenc 1:0

	  Sweep all funds from account #0 of wallet 1 to wallet 2:
	  $ mmgen-xmrwallet sweep *.akeys.mmenc 1:0,2

	  Send 0.1 XMR from account #0 of wallet 2 to an external address:
	  $ mmgen-xmrwallet transfer *.akeys.mmenc 2:0:<monero address>,0.1

	  Sweep all funds from account #0 of wallet 2 to a new address, saving the
	  transaction to a file:
	  $ mmgen-xmrwallet --do-not-relay sweep *.akeys.mmenc 2:0

	  Relay the created sweep transaction via a host on the Tor network:
	  $ mmgen-xmrwallet --tx-relay-daemon=abcdefghijklmnop.onion:127.0.0.1:9050 relay *XMR*.sigtx

	  MMGEN v13.1.dev009             January 2022               MMGEN-XMRWALLET(1)
