	  MMGEN-AUTOSIGN: Auto-sign MMGen transactions and message files
	  USAGE:          mmgen-autosign [opts] [command]
	  OPTIONS:
	  -h, --help            Print this help message
	      --longhelp        Print help message for long options (common options)
	  -c, --coins c         Coins to sign for (comma-separated list)
	  -I, --no-insert-check Don’t check for device insertion
	  -l, --led             Use status LED to signal standby, busy and error
	  -m, --mountpoint M    Specify an alternate mountpoint 'M' (default: '/mnt/tx')
	  -M, --mnemonic-fmt F  During setup, prompt for mnemonic seed phrase of format
	                        'F' (choices: 'mmgen','bip39'; default: 'mmgen')
	  -n, --no-summary      Don’t print a transaction summary
	  -s, --stealth-led     Stealth LED mode - signal busy and error only, and only
	                        after successful authorization.
	  -S, --full-summary    Print a full summary of each signed transaction after
	                        each autosign run. The default list of non-MMGen outputs
	                        will not be printed.
	  -q, --quiet           Produce quieter output
	  -v, --verbose         Produce more verbose output


	                                COMMANDS

	  gen_key - generate the wallet encryption key and copy it to '/mnt/tx'
	  setup   - generate the wallet encryption key and wallet
	  wait    - start in loop mode: wait-mount-sign-unmount-wait


	                               USAGE NOTES

	  If invoked with no command, the program mounts a removable device containing
	  unsigned MMGen transactions and/or message files, signs them, unmounts the
	  removable device and exits.

	  If invoked with 'wait', the program waits in a loop, mounting the removable
	  device, performing signing operations and unmounting the device every time it
	  is inserted.

	  On supported platforms (currently Orange Pi, Rock Pi and Raspberry Pi boards),
	  the status LED indicates whether the program is busy or in standby mode, i.e.
	  ready for device insertion or removal.

	  The removable device must have a partition labeled MMGEN_TX with a user-
	  writable root directory and a directory named '/tx', where unsigned MMGen
	  transactions are placed. Optionally, the directory '/msg' may also be created
	  and unsigned message files created by `mmgen-msg` placed in this directory.

	  On the signing machine the mount point '/mnt/tx' must exist and /etc/fstab
	  must contain the following entry:

	      LABEL='MMGEN_TX' /mnt/tx auto noauto,user 0 0

	  Transactions are signed with a wallet on the signing machine (in the directory
	  '/dev/shm/autosign') encrypted with a 64-character hexadecimal password saved
	  in the file `autosign.key` in the root of the removable device partition.

	  The password and wallet can be created in one operation by invoking the
	  command with 'setup' with the removable device inserted.  In this case, the
	  user will be prompted for a seed mnemonic.

	  Alternatively, the password and wallet can be created separately by first
	  invoking the command with 'gen_key' and then creating and encrypting the
	  wallet using the -P (--passwd-file) option:

	      $ mmgen-walletconv -r0 -q -iwords -d/dev/shm/autosign -p1 -P/mnt/tx/autosign.key -Llabel

	  Note that the hash preset must be '1'.  Multiple wallets are permissible.

	  For good security, it's advisable to re-generate a new wallet and key for
	  each signing session.

	  This command is currently available only on Linux-based platforms.

	  MMGEN v13.2.0                  August 2022                 MMGEN-AUTOSIGN(1)
