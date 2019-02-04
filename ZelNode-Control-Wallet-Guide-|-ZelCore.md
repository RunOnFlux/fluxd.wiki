## BETA, BETA, BETA! - TESTNET!
## Downloads (as of 02Feb2019)

[ZelCore Full Node BETA](https://zelcore.io/downloads/nodes/testnetv6/zelcoreNodes.exe) <<<---Portable Windows version only

***

## Guide for using ZelCore Full Node as Control Wallet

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
  * ZelCore Full Node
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
### (Windows, ZelCore Full Node as control wallet)

1. Launch ZelCore, select **TEST COIN** asset (add asset to Portfolio if its not there), and launch Full Node mode.
![testnet coin](https://cdn.discordapp.com/attachments/406558417386471424/542051098886799360/unknown.png)
2. Wait for Full Node to initialize, select **Launch Test Coin** and allow wallet to fully sync to 100%.
3. Select **Tools**, then **Open ZelNodes management**.
![zelnodes management](https://cdn.discordapp.com/attachments/540391965250945032/540393190444892161/unknown.png)
4. Select **Setup ZelNodes**.
## 5. This is a step-by-step guide built into ZelCore. Follow the instructions to easily set up your ZelNode control wallet.
6. Back up your address/priv keys in your desired file location by selecting the file path and clicking **Backup all addresses**.
7. Set the Automatic Log Out slider to **Never** so ZelCore does not log out during setup steps. Click **Next Step**.\
_Remember to set the Automatic Log Out slider back to your original settings after ZelNode setup._
![timeout slider](https://i.gyazo.com/67a57936e8cb7ede196db7110b1d7f5b.gif)
8. ZelCore will automatically configure your zelcash.conf file to work with ZelNodes. Select **Next Step**.
![zelcash.conf on control wallet](https://cdn.discordapp.com/attachments/540391965250945032/540420848688037917/unknown.png)
9. Select which tier of ZelNode you wish to set up.
![node tier](https://i.gyazo.com/396c8058a02a0cf2f67d64bd1240bc13.gif)
10. Enter the IP address of your VPS/server and select **Next Step**. If you do not have a server, select **I do not have a Server** and follow instructions for setting up a VPS.
![enter VPS IP](https://i.gyazo.com/89d3c6bcf085fea2644ad21fbadb45c0.gif)
11. Now you must select the address which holds the collateral for your ZelNode. If you have not performed the transfer, select **Generate a new address** and transfer _**EXACTLY 10,000/25,000/100,000**_ ZelCash to your new address (click the address to copy to clipboard), depending on which tier you wish to stand up. Remember to account for any possible transaction fees.
![copy new address](https://i.gyazo.com/aa3d40359c96cb3422e6e86fe7c66267.gif)
![zelnodeprivkey](https://i.gyazo.com/afdbdac452ad837c165a9d42a98d1fca.gif)
![tx funds](https://i.gyazo.com/2790843620270fede12b8203c050bc77.gif)
_You can select **Backup Private Key next** to see your ZelNode private key. You can write it down to save for later reference. Close the _Private Key_ window_
12. If sending funds to a new address, wait until the balance is confirmed. After the transaction is confirmed, click **Refresh list** and select the ZelNode output that holds your collateral amount.
![Select zelnode tx output](https://cdn.discordapp.com/attachments/540391965250945032/540411667343736852/unknown.png)
13. Enter the nickname for your ZelNode, e.g. _ParkerBasic1_, and select **Continue ZelNode Setup**.
![alias name](https://i.gyazo.com/521bef4052f100b48ff6471b757d9aff.gif)
14. Your auto-generated zelnode.conf file will be shown. The daemon must restart to finish configuration. Select **Save and Continue**.
![zelnode.conf gen](https://cdn.discordapp.com/attachments/540391965250945032/540412662744612876/unknown.png)
15. The daemon will restart, allow 60 seconds for relaunch and syncing.
16. The required zelcash.conf file for your ZelNode/VPS/server is auto-generated and shown. Select **Copy configuration to clipboard**. This text must be pasted into _~/.zelcash/zelcash.conf_ on your ZelNode.
* Make sure your daemon is stopped: `~/zelcash/src/.zelcash-cli stop`
* On the VPS/server, use command `sudo nano ~/.zelcash/zelcash.conf`, then right-click in the screen area to paste your configuration, `CTRL+X`, then `Y`, then **Enter key** to save and exit the text editor.
![zelcash.conf zelnode](https://cdn.discordapp.com/attachments/540391965250945032/540413419585798180/unknown.png)
17. Restart the daemon on your ZelNode.
* `~/zelcash/src/.zelcashd`
18. Back on ZelCore, select **Activate my ZelNode** to activate your ZelNode in the control wallet.
![activation](https://cdn.discordapp.com/attachments/540391965250945032/540414704439394304/unknown.png)
19. On your ZelNode, activate the ZelNode
* `~/zelcash/src/.zelcash-cli startzelnode local false`\
You will see a _successful_ message if everything is working correctly.
20. In ZelCore, you can click **Show On Network** to see your newly stood up ZelNode. _Note: It could take a few minutes to show up on the network.__
21. You can use the network utility to view All ZelNodes, ZelNodes by tier, and stats summary of ZelNodes.
![zelnode network](https://i.gyazo.com/a3cce3f8673546ddfb39fec927203639.gif)