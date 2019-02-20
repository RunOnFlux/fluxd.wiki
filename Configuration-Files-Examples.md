## Examples of what your configuration files should look like

***
**NOTES:**
### If you used your full node wallet for testnet, you must edit your zelcash.conf. Use #2 below for example
* Do not need to put any info into _zelnode.conf_ file that is on your VPS. Ignore it.
***
## Contents
1. Zelcash.conf on ZelNode/VPS (./zelcash/zelcash.conf)
2. Zelcash.conf on Control Wallet
    * **Windows:** `C:\Users\YOURUSERNAME\AppData\Roaming\Zelcash\zelcash.conf`
    * **MacOS:** `~/Library/Application Support/zelcash/zelcash.conf`
    * **Linux:** `~/.zelcash/zelcash.conf`
3. Zelnode.conf on Control Wallet
    * **Windows:** `C:\Users\YOURUSERNAME\AppData\Roaming\Zelcash\zelnode.conf`
    * **MacOS:** `~/Library/Application Support/zelcash/zelnode.conf`
    * **Linux:** `~/.zelcash/zelnodehttps://zelcore.io/zelcashbootstraptxindex.zip.conf`

***
# 1. Zelcash.conf on VPS example:
![zelcash.conf example - VPS](https://cdn.discordapp.com/attachments/406558417386471424/547863100393521154/unknown.png) \
**Copy/paste info**
```
rpcuser=username
rpcpassword=[RANDOMPASSWORD]
rpcallowip=127.0.0.1
zelnode=1
zelnodeprivkey=[YOUR ZELNODE PRIV KEY]
listen=1
server=1
daemon=1
txindex=1
logtimestamps=1
maxconnections=256
externalip=[VPS IP w/o Port]
bind=[VPS IP w/o Port]
addnode=epxlorer.zel.cash
addnode=explorer.zel.zelcore.io
```
# 2. Zelcash.conf on Control Wallet example:
![zelcash.conf - Control wallet](https://cdn.discordapp.com/attachments/406558417386471424/547863768735154197/unknown.png) \
**Copy/paste info:**
```
rpcuser=username
rpcpassword=[RANDOMPASSWORD]
rpcallowip=127.0.0.1
server=1
daemon=1
txindex=1
logtimestamps=1
maxconnections=256
addnode=explorer.zel.cash
addnode=explorer.zel.zelcore.io
```
# 3. Zelnode.conf on Control Wallet example
![zelnode.conf-control wallet](https://media.discordapp.net/attachments/406558417386471424/547862674634178560/unknown.png?width=961&height=165)