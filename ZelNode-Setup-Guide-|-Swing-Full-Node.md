## BETA BETA BETA
## Downloads (as of 02Feb2019)

[Swing Nodes Beta](https://zelcore.io/downloads/nodes/testnetv6/SwingWalletNodes.zip)\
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

_NOTES:_
> you just need to put the binaries inside the folder and execute ZelCashSwingWalletUI.jar
also, because we are on testnet, if you add, change or delete a zelnode, before you restart the wallet so that the changes take effect you will have to copy zelnode.conf file from appdata\zelcash folder to appdata\zelcash\testnet6 folder of the testnet blockchain

## Guide for using ZelCash Swing/Full Node as Control Wallet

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
* Unique, static IP address (per ZelNode)
* PC with control wallet (does not need to be open to collect rewards)
  * ZelCash Swing/Full Node
  * Swing/Full Node wallet
  * ZelCash Daemon
* Successfully pass benchmarking
* 97%+ uptime requirement

_If you are using your own hardware, the minimum recommended system specs can be_ [found here](https://medium.com/@ZelOfficial/zelnodes-dates-specs-network-upgrade-payout-cycles-et-al-8c5b84fbbf70)

_Control wallet will be the address where the collateral is stored and rewards are deposited. There is no ZelCash held on the VPS/server/ZelNode._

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
### (Windows, ZelCash Swing/Full Node as control wallet)