## Downloads (as of 02Feb2019)
Pre-compiled binaries\
**_Mac:_**\
[daemon](https://zelcore.io/downloads/nodes/testnetv6/zelcashd-mac)\
[CLI](https://zelcore.io/downloads/nodes/testnetv6/zelcash-cli-mac)\
**_Linux:_**\
[daemon](https://zelcore.io/downloads/nodes/testnetv6/zelcashd)\
[CLI](https://zelcore.io/downloads/nodes/testnetv6/zelcash-cli)\
**_Windows:_**\
[daemon](https://zelcore.io/downloads/nodes/testnetv6/zelcashd.exe)\
[CLI](https://zelcore.io/downloads/nodes/testnetv6/zelcash-cli.exe)\
**_Source:_**\
https://github.com/zelcash/zelcash/tree/beta_nodes
***


## Guide for using ZelCash Daemon As Control Wallet

This page will provide detailed steps to standing up a ZelNode (works for BAMF, Super, or Basic).
### You should have your VPS or server hardware chosen and stood up by this step. Please see [this page](https://github.com/zelcash/zelcash/wiki/Selecting-VPS-providers-or-bare-metal-hardware) for selecting the proper equipment.

***

# Requirements
* ZelCash Collateral
  * Basic ZelNode - 10,000 ZelCash
  * Super ZelNode - 25,000 ZelCash
  * BAMF ZelNode - 100,000 ZelCash
* ZelNode Server - VPS meets the required specifications (DigitalOcean droplets used as baseline)
  * Basic - 2vCores | 4GB RAM | 50GB SSD | 2.5TB total monthly up/down bandwidth
  * Super - 4vCores | 8GB RAM | 150GB SSD | 4TB total monthly up/down bandwidth
  * BAMF - 8vCores | 32GB RAM | 600GB SSD | 6TB total monthly up/down bandwidth

_If you are using your own hardware, the minimum recommended system specs can be found_ [here](https://medium.com/@ZelOfficial/zelnodes-dates-specs-network-upgrade-payout-cycles-et-al-8c5b84fbbf70)
* PC/mobile device with control wallet (does not need to be open to collect rewards)
  * ZelCore Full Node
  * Swing/Full Node wallet
  * ZelCash Daemon
* Unique, static IP address (per ZelNode)
* Successfully pass benchmarking
* 97%+ uptime requirement

_Control wallet will be the address where the collateral is stored and rewards are deposited_

_The VPS will run the ZelNodes daemon with a fully synced copy of the chain data_

***
# Overview of Setup Process
1. Gather required parameters to link control wallet with ZelNode
2. Transfer collateral to new t-address for storage and rewards
3. Use the transaction information to set up the ZelNode configuration file
4. Enter required parameters into zelcash configuration files on both control wallet and ZelNode
5. Activate the ZelNode through the control wallet

***
# Detailed Setup Steps 
### (Windows, ZelCash Daemon as control wallet)
_NOTE: Set up 2 CMD windows in your daemon/cli directory. Run zelcashd in 1 window (this will run continually). Window 2 will be where you call zelcash-cli (this will only run for each command, don't try to launch zelcash-cli, it will just close the window._
1. Using the control wallet (daemon on your everyday PC, not VPS), run the command `zelcash-cli createzelnodekey`. This will be the ZelNode private key, not the priv key for your collateral/rewards address.
2. On the control wallet, run the command `zelcash-cli getnewaddress`. This will be your collateral storage and rewards payout address. This must be a transparent address (t-address).
3. Transfer your collateral for your desired tier of ZelNode to the address generated in Step 2. Ensure you send enough to cover any transaction fees. _Triple check the receiving address. We cannot help you if you transfer funds to the wrong address_.
4. Once your transfer is confirmed (check the address at [ZelCash Testnet Explorer](https://testnetnodes.zel.cash), needs 2 confirmations minimum), use your control wallet to run the command `zelcash-cli getzelnodeoutputs`.
5. On the control wallet PC, navigate to _%AppData%\Roaming\ZelCash\testnet6_, open _zelnode.conf_ in a text editor, and add your ZelNode details from Steps 1 and 4.

### Format:
**[ZelnodeName] [ZelNode IP address:port] [priv key from Step 1] [ZelNode output from Step 4] [Tx output digit from Step4]**\
_There are spaces between the brackets. Call your [ZelnodeName] anything you want._
### Example:
ZelNode1 168.104.100.190:26125 1234567890H9sA5ArE5Y9rrrrgAfRtKLYUp 13c385119f135c215a2bef7de37b534f1ac27f4d0f23c105d8ee431f9b797105 0

**Testnet uses port `26125`. After activation to mainnet, use port `16125`**

6. On the control wallet PC, navigate to _%AppData%\Roaming\ZelCash\_, open _zelcash.conf_ in a text editor, and add the following lines:
```
rpcuser=long random username
rpcpassword=longer random password
rpcallowip=127.0.0.1
server=1
daemon=1
txindex=1
logtimestamps=1
maxconnections=256
```
Save and close the file, then restart the control wallet.


7. On the ZelNode, navigate to _.zelcash/_ directory and open _zelcash.conf_ in nano or VIM to add the following lines:
```
rpcuser=long random username
rpcpassword=longer random password
rpcallowip=127.0.0.1
zelnode=1
zelnodeprivkey=Result of Step 1
listen=1
server=1
daemon=1
txindex=1
logtimestamps=1
maxconnections=256
externalip=your ZelNode public ip address
bind=your ZelNode public ip address
```
Save and close the file, then restart the ZelNode daemon

8. On the control wallet, run the command `zelcash-cli startzelnode alias false [ZelnodeName]`.

9. If everything was successful, you should see:
```
"overall": "Successfully started 1 zelnodes, failed to start 0, total 1",

"detail":[{

  "alias": [ZelNode Name],

  "result": "success",

  "error": ""

}]
```
10. On the ZelNode daemon, run the command `zelcash-cli startzelnode local false`. You should see a successful response.

To view the status of your ZelNode, use the command `zelcash-cli getzelnodestatus` on the ZelNode daemon.
