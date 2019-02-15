## BETA BETA BETA - In Progress
## Downloads (as of 02Feb2019)

[Swing Nodes Beta](https://zelcore.io/downloads/nodes/testnetv6/SwingWalletNodes.zip) <<<---Windows Swing
### Huge thanks to Valter/Cabecinha84 for all his hard work on updating the ZelCash Swing Wallet

***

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
### (ZelCash Swing/Full Node as control wallet)

***
1. Before launching Swing wallet, make sure you have the current daemon and CLI binaries placed in the Swing wallet folder (e.g. Windows: C:\Program Files\ZelCashSwingWallet\App).
2. If you previously had a version of Swing or ZelCore Full Node running on your machine, backup the whole _zelcash_ folder and store securely in case any issues arise (E.g. Windows: C:\Users\YOURUSERNAME\AppData\Roaming\Zelcash).
3. Launch _ZelCashSwingWalletUI_. Allow Swing time to initialize and sync.
4. Go to _Own Addresses_ tab, and select _New T (Transparent) Address_ button to create a new address.
![new address](https://cdn.discordapp.com/attachments/406558417386471424/541761244806512661/new_address.PNG)
5. _Optional_: Name your new address (e.g. zelNodeBasic1).
![name address](https://cdn.discordapp.com/attachments/406558417386471424/541761257796141066/address_label.PNG)
6. Fund that address with EXACTLY 10,000 ZelCash for Basic, 25,000 for Super, or 100,000 for BAMF.
![fund address](https://cdn.discordapp.com/attachments/406558417386471424/541761267640041485/fund_address.PNG)
7. In the toolbar, select _ZelNodes_, then _New ZelNode_.
![new zelnode](https://cdn.discordapp.com/attachments/406558417386471424/541761196085346304/zelnodes_menu.PNG)
8. Add your ZelNode information to the _Create ZelNode_ popup. Open up a Notepad file, or other note-taking resource.
* **ZelNode Alias** - Can name the ZelNode anything you like (E.g.: _trial123Basic1_)
* **Address (IP:Port Number)** - The IP address & port of your ZelNode VPS/server
* **ZelNode Key** - Swing will auto-populate this field
* **ZelNode Output** - Swing will automatically populate the dropdown with transactions that match the collateral for an address (E.g. after you send EXACTLY 10,000 Zel to an address for a Basic, etc.).
_ZelNode Address_ and _ZelNode Amount_ will auto-populate so you can ensure you chose the correct _ZelNode Output_ for the ZelNode tier you want to set up.
* _Copy all this information into Notepad for use later when setting up ZelNode VPS/server._
![ZelNode setup](https://cdn.discordapp.com/attachments/406558417386471424/541764044609290240/zelnode_setup.PNG)
9. Click _Save_.
10. Swing wallet will display a message that your ZelNode was added and the zelnode.conf file and that the wallet needs to be restarted and reindexed if its your first node.\
![copy zelnode.conf](https://cdn.discordapp.com/attachments/406558417386471424/546008456377925663/unknown.png)
11. Copy the _zelnode.conf_ file into the zelcash/testnet6/ folder.
12. Press ""Yes" to quit and restart the Swing wallet.
13. Upon launch, a popup will ask to reindex. Select the _Yes, reindex_ option. Allow up to 2 minutes for Swing to close and restart. Let the wallet launch and sync.
14. Follow the Wiki page for setting up your VPS/server and the required config files.
15. Once everything is ready to activate, Click the **ZelNodes** tab, on the left field, find the ZelNode you wish to start, right click, and select _Start ZelNode_.
![start zelnode](https://cdn.discordapp.com/attachments/406558417386471424/541761231850045457/start_zelnode.PNG)