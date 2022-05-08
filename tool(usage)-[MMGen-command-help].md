	USAGE INFORMATION FOR MMGEN-TOOL COMMANDS:

	  Unquoted arguments are mandatory
	  Quoted arguments are optional, default values will be used
	  Argument types and default values are shown in square brackets

	  Help/usage commands:

	    help  "command_name" [str='']
	    usage "command_name" [str='']

	  General string conversion and hashing utilities:

	    b32tohex    b32num [str or STDIN] "pad" [int=0]
	    b58chktohex b58chk_num [str or STDIN]
	    b58tobytes  b58num [str or STDIN] "pad" [int=0]
	    b58tohex    b58num [str or STDIN] "pad" [int=0]
	    b6dtohex    b6d_num [str or STDIN] "pad" [int=0]
	    bytespec    dd_style_byte_specifier [str]
	    bytestob58  infile [str] "pad" [int=0]
	    hash160     hexstr [str or STDIN]
	    hash256     string_or_bytes [str] "file_input" [bool=False] "hex_input" [bool=False]
	    hexdump     infile [str] "cols" [int=8] "line_nums" [str='hex']
	    hexlify     infile [str]
	    hexreverse  hexstr [str or STDIN]
	    hextob32    hexstr [str or STDIN] "pad" [int=0]
	    hextob58    hexstr [str or STDIN] "pad" [int=0]
	    hextob58chk hexstr [str or STDIN]
	    hextob6d    hexstr [str or STDIN] "pad" [int=0] "add_spaces" [bool=True]
	    id6         infile [str]
	    id8         infile [str]
	    randb58     "nbytes" [int=32] "pad" [int=0]
	    randhex     "nbytes" [str='32']
	    str2id6     string [str or STDIN]
	    to_bytespec n [int] dd_style_byte_specifier [str] "fmt" [str='0.2'] "print_sym" [bool=True]
	    unhexdump   infile [str]
	    unhexlify   hexstr [str or STDIN]

	  Cryptocoin key/address utilities:

	    addr2pubhash         addr [str or STDIN]
	    addr2scriptpubkey    addr [str or STDIN]
	    eth_checksummed_addr addr [str or STDIN]
	    hex2wif              privhex [str or STDIN]
	    privhex2addr         privhex [str or STDIN] "output_pubhex" [bool=False]
	    privhex2pubhex       privhex [str or STDIN]
	    pubhash2addr         pubhashhex [str or STDIN]
	    pubhex2addr          pubkeyhex [str or STDIN]
	    pubhex2redeem_script pubkeyhex [str or STDIN]
	    randpair
	    randwif
	    redeem_script2addr   redeem_scripthex [str or STDIN]
	    scriptpubkey2addr    hexstr [str or STDIN]
	    wif2addr             wifkey [str or STDIN]
	    wif2hex              wifkey [str or STDIN]
	    wif2redeem_script    wifkey [str or STDIN]
	    wif2segwit_pair      wifkey [str or STDIN]

	  Seed phrase utilities (valid formats: 'mmgen' (default), 'bip39', 'xmrseed'):

	    hex2mn             hexstr [str or STDIN] "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')]
	    mn2hex             seed_mnemonic [str or STDIN] "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')]
	    mn2hex_interactive "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')] "mn_len" [int=24] "print_mn" [bool=False]
	    mn_printlist       "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')] "enum" [bool=False] "pager" [bool=False]
	    mn_rand128         "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')]
	    mn_rand192         "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')]
	    mn_rand256         "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')]
	    mn_stats           "fmt" [str='mmgen' (valid options: 'mmgen','bip39','xmrseed')]

	  Utilities for viewing/checking MMGen address and transaction files:

	    addrfile_chksum    mmgen_addrfile [str]
	    keyaddrfile_chksum mmgen_keyaddrfile [str]
	    passwdfile_chksum  mmgen_passwdfile [str]
	    txview             mmgen_tx_file(s) [str] "pager" [bool=False] "terse" [bool=False] "sort" [str='addr' (valid options: 'addr','raw')] "filesort" [str='mtime' (valid options: 'mtime','ctime','atime')]

	  File encryption and decryption:

	    decrypt infile [str] "outfile" [str=''] "hash_preset" [str='']
	    encrypt infile [str] "outfile" [str=''] "hash_preset" [str='']

	  File utilities:

	    extract_key_from_geth_wallet wallet_file [str] "check_addr" [bool=True]
	    find_incog_data              filename [str] incog_id [str] "keep_searching" [bool=False]
	    rand2file                    outfile [str] nbytes [str] "threads" [int=4] "silent" [bool=False]

	  Key, address or subseed generation from an MMGen wallet:

	    gen_addr               mmgen_addr [str] "wallet" [str=''] "target" [str='addr']
	    gen_key                mmgen_addr [str] "wallet" [str='']
	    get_subseed            subseed_idx [str] "wallet" [str='']
	    get_subseed_by_seed_id seed_id [str] "wallet" [str=''] "last_idx" [int=100]
	    list_shares            share_count [int] "id_str" [str='default'] "master_share" [int=0 (min:1, max:1024, 0=no master share)] "wallet" [str='']
	    list_subseeds          subseed_idx_range [str] "wallet" [str='']

	  Tracking wallet commands using the JSON-RPC interface:

	    add_label      mmgen_or_coin_addr [str] label [str]
	    daemon_version
	    getbalance     "minconf" [int=1] "quiet" [bool=False] "pager" [bool=False]
	    listaddress    mmgen_addr [str] "minconf" [int=1] "pager" [bool=False] "showempty" [bool=True] "showbtcaddr" [bool=True] "age_fmt" [str='confs' (valid options: 'confs','block','days','date','date_time')]
	    listaddresses  "mmgen_addrs" [str='' (range or list)] "minconf" [int=1] "showempty" [bool=False] "pager" [bool=False] "showbtcaddrs" [bool=True] "all_labels" [bool=False] "sort" [str='' (valid options: 'reverse','age')] "age_fmt" [str='confs' (valid options: 'confs','block','days','date','date_time')]
	    remove_address mmgen_or_coin_addr [str]
	    remove_label   mmgen_or_coin_addr [str]
	    twview         "pager" [bool=False] "reverse" [bool=False] "wide" [bool=False] "minconf" [int=1] "sort" [str='age'] "age_fmt" [str='confs' (valid options: 'confs','block','days','date','date_time')] "show_mmid" [bool=True] "wide_show_confs" [bool=True]

	  To force a command to read from STDIN instead of file (for commands taking
	  a filename as their first argument), substitute "-" for the filename.

	EXAMPLES:

	  Generate a random Bech32 public/private keypair for LTC:
	  $ mmgen-tool -r0 --coin=ltc --type=bech32 randpair

	  Generate a DASH compressed public key address from the supplied WIF key:
	  $ mmgen-tool --coin=dash --type=compressed wif2addr XJkVRC3eGKurc9Uzx1wfQoio3yqkmaXVqLMTa6y7s3M3jTBnmxfw

	  Generate a well-known burn address:
	  $ mmgen-tool hextob58chk 000000000000000000000000000000000000000000

	  Generate a random 12-word seed phrase:
	  $ mmgen-tool -r0 mn_rand128

	  Same as above, but get additional entropy from user:
	  $ mmgen-tool mn_rand128

	  Encode bytes from a file to base 58:
	  $ mmgen-tool bytestob58 /etc/timezone pad=20

	  Reverse a hex string:
	  $ mmgen-tool hexreverse "deadbeefcafe"

	  Same as above, but use a pipe:
	  $ echo "deadbeefcafe" | mmgen-tool hexreverse -

	  MMGEN v13.1.0                  May 2022                 MMGEN-TOOL(USAGE)(1)
