#### mmgen-tool --help
    MMGEN-TOOL:  Perform various BTC-related operations
    USAGE:       mmgen-tool [opts] <command> <args>
    OPTIONS:
      -h, --help            Print this help message
      -q, --quiet           Produce quieter output
      -r, --usr-randchars n Get 'n' characters of additional randomness from
                            user (min=10, max=80)
      -v, --verbose         Produce more verbose output

    COMMANDS:
      File operations
      hexdump      - encode data into formatted hexadecimal form (file or stdin)
      unhexdump    - decode formatted hexadecimal data (file or stdin)

      MMGen-specific operations
      id8          - generate 8-character MMGen ID checksum for file (or stdin)
      id6          - generate 6-character MMGen ID checksum for file (or stdin)
      check_addrfile - compute checksum and address list for MMGen address file

      Bitcoin operations:
      strtob58     - convert a string to base 58
      hextob58     - convert a hexadecimal number to base 58
      b58tohex     - convert a base 58 number to hexadecimal
      b58randenc   - generate a random 32-byte number and convert it to base 58
      randwif      - generate a random private key in WIF format
      randpair     - generate a random private key/address pair
      wif2hex      - convert a private key from WIF to hex format
      hex2wif      - convert a private key from hex to WIF format
      wif2addr     - generate a Bitcoin address from a key in WIF format
      pubkey2addr  - convert Bitcoin public key to address
      pubkey2hexaddr - convert Bitcoin public key to address in hex format
      hexaddr2addr - convert Bitcoin address from hex to base58 format
      addr2hexaddr - convert Bitcoin address from base58 to hex format
      privhex2addr - generate Bitcoin address from private key in hex format

      Miscellaneous operations:
      hexreverse   - reverse bytes of a hexadecimal string
      hexlify      - display string in hexadecimal format
      sha256x2     - compute a double sha256 hash of data
      getrand      - print 'n' bytes (default 32) of random data in hex format

      Encryption operations:
      encrypt      - encrypt a file using MMGen's encryption suite
      decrypt      - decrypt an MMGen-encrypted file
        MMGen encryption suite:
          * Key: Scrypt (user-configurable hash parameters, 32-byte salt)
          * Enc: AES256_CTR, 16-byte rand IV, sha256 hash + 32-byte nonce + data
          * The encrypted file is indistinguishable from random data

      Mnemonic operations (choose "electrum" (default), "tirosh" or "all"
      wordlists):
      mn_rand128   - generate random 128-bit mnemonic
      mn_rand192   - generate random 192-bit mnemonic
      mn_rand256   - generate random 256-bit mnemonic
      mn_stats     - show stats for mnemonic wordlist
      mn_printlist - print mnemonic wordlist

      Bitcoind operations (bitcoind must be running):
      listaddresses - show MMGen addresses and their balances
      getbalance    - like 'bitcoind getbalance' but shows confirmed/unconfirmed,
                      spendable/unspendable
      viewtx        - show raw/signed MMGen transaction in human-readable form

      IMPORTANT NOTE: Though MMGen mnemonics use the Electrum wordlist, they're
      computed using a different algorithm and are NOT Electrum-compatible!

    Type 'mmgen-tool <command> --help for usage information on a particular
    command
