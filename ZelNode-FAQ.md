# Under Construction

* Directory paths for control wallets on testnet: \
**Windows:** `C:\Users\YOURUSERNAME\AppData\Roaming\Zelcash\testnet6` \
**MacOS:** `~/Library/Application Support/zelcash/testnet6` \
**Linux:** `~/.zelcash/testnet6`

testnet6 folder holds your testnet wallet.dat and zelnode.conf files. \Zelcash\ folder holds the zelcash.conf file.

* ECONNREFUSED 127.0.0.1 \
The daemon and CLI are having trouble communicating. Make sure you have `testnet=1` in your zelcash.conf file.