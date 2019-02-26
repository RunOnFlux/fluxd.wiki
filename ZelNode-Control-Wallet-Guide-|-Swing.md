## Downloads (as of 26Feb2019)

### [ZELmate Swing Wallet v7.0.2 Download](https://github.com/zelcash/zelcash-swing-wallet/releases/tag/v7.0.2)
### Huge thanks to Valter/Cabecinha84 for all his hard work on updating the ZelCash Swing Wallet


***

## Guide for using ZelCash Swing/Full Node as Control Wallet

This page will provide detailed steps to standing up a ZelNode (works for BAMF, Super, or Basic).
### You should have your VPS or server hardware chosen and stood up by this step. Please see [this page](https://github.com/zelcash/zelcash/wiki/Selecting-VPS-providers-or-bare-metal-hardware) for selecting the proper equipment.

***

# Detailed Setup Steps 
### (ZelCash Swing/Full Node as control wallet)

***
1. Install the ZELmate wallet (.exe -> Windows, .deb -> Linux, .dmg -> MacOS)
2. If you previously had a version of Swing or ZelCore Full Node on your machine, backup the **wallet.dat** file and store securely in case any issues arise (E.g. **Windows**: C:\Users\YOURUSERNAME\AppData\Roaming\Zelcash\wallet.dat).
3. Launch _ZELmate_. Allow time to initialize and sync.
4. Go to _Own Addresses_ tab, and select _New T (Transparent) Address_ button to create a new address.
![new address](https://cdn.discordapp.com/attachments/406558417386471424/541761244806512661/new_address.PNG)
5. _Optional_: Name your new address (e.g. zelNodeBasic1).
![name address](https://cdn.discordapp.com/attachments/406558417386471424/541761257796141066/address_label.PNG)
6. Fund that address with **EXACT** amount in a **SINGLE TRANSACTION** (10,000 ZelCash for Basic, 25,000 for Super, or 100,000 for BAMF).
![fund address](https://cdn.discordapp.com/attachments/406558417386471424/541761267640041485/fund_address.PNG)
7. In the toolbar, select _ZelNodes_, then _New ZelNode_.
![new zelnode](https://cdn.discordapp.com/attachments/406558417386471424/547639324221374480/unknown.png)
8. Add your ZelNode information to the _Create ZelNode_ popup. Open up a Notepad file, or other note-taking resource.
* **ZelNode Alias** - Can name the ZelNode anything you like (E.g.: _trial123Basic1_)
* **Address (IP:Port Number)** - The IP address & port of your ZelNode VPS/server
* **ZelNode Key** - Swing will auto-populate this field
* **ZelNode Output** - Swing will automatically populate the dropdown with transactions that match the collateral for an address (E.g. after you send EXACTLY 10,000 Zel to an address for a Basic, etc.).
_ZelNode Address_ and _ZelNode Amount_ will auto-populate so you can ensure you chose the correct _ZelNode Output_ for the ZelNode tier you want to set up.
* _Copy the ZelNode Key into Notepad for use later when setting up ZelNode VPS/server._
![ZelNode setup](https://cdn.discordapp.com/attachments/406558417386471424/541764044609290240/zelnode_setup.PNG)
9. Click _Save_.
10. ZELmate will display a message that your ZelNode was added and the zelnode.conf file and that the wallet needs to be restarted and reindexed if its your first node.\
![copy zelnode.conf](https://cdn.discordapp.com/attachments/406558417386471424/546008456377925663/unknown.png)
11. Press "Yes" to quit and restart ZELmate. Let the wallet launch and sync completely.
12. Follow the Wiki page for setting up your VPS/server and the required config files.
13. Once everything is ready to activate, Click the **ZelNodes** tab, on the left field, find the ZelNode you wish to start, right click, and select _Start ZelNode_.
![start zelnode](https://cdn.discordapp.com/attachments/406558417386471424/541761231850045457/start_zelnode.PNG)