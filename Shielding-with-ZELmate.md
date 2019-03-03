### This guide was created by Community Moderator DK808. Thanks!
We will update with photos/video soon.
***
## Shielding and why it's necessary
For Zcash and Zcash-forked coins (like ZelCash), freshly minted (coinbase) coins must be shielded to make them spendable. Your ZelNode rewards are received by you as coinbase coin, as they are sent to you directly from each block find. The shielding action will send your coinbase coin to a private address (Z-address) of your choosing, which will shield them. From the Z-address, you can send the shielded coins back to a transparent address (T-address) of your choosing, like your light ZelCash address in ZelCore, and your rewards are now spendable and can Tx anywhere.

This rewards distribution method was selected as it is a completely trustless system; from the moment of the block find, you as the node operator are always in control of your rewards without having to trust an intermediary. For example, there are projects that will shield your rewards for you, but first your rewards must be sent to a specific address that you do not control, the shielding is performed, and the coin is distributed back to you. This method is highly centralized and needing to trust a 3rd party goes against the ethos of the Zel Project. In the future, ZelCore will continually add features to make shielding easier for the operator.

**Note:** Coinbase coins require 100 confirmations from block find to mature. The shielding process will take 2 confirms, and then you can send your rewards to an address of your choosing, which will take another 2 confirms.

***
# Shield your Node rewards with ZELmate

1. Launch ZELmate and allow to fully sync.
2. If you have not created a z-address for shielding, go to "Own Addresses" and select "New Z (Private) Sapling Address". You can name it if you wish (e.g. "shielding address").
![new sapling addy](https://cdn.discordapp.com/attachments/406558417386471424/551825301127168001/create_z_addy_for_shielding.PNG)
3. Go to "ZelNodes" tab and select the "Shield ZelNode(s) Reward(s)" button.
![select shield button](https://cdn.discordapp.com/attachments/406558417386471424/551825325571440640/shield_button.PNG)
4. Confirm that you want to shield. You can select any z-addresses available in your wallet.
![shield OK](https://cdn.discordapp.com/attachments/406558417386471424/551825341589618689/shielding_z_addy.PNG)
5. ZELmate will shield as much coin as it can. If there are many rewards, you might have to perform this process more than once.
![shield success](https://cdn.discordapp.com/attachments/406558417386471424/551825328918495299/shield_success.PNG)
6. Shielding causes a transaction to your z-address and needs to be confirmed once before you can spend the coins. \
**Top screen shows the shielding transaction is not confirmed. Second shows it is confirmed and the coin can now be spent.**
![not confirmed](https://cdn.discordapp.com/attachments/406558417386471424/551825336397070337/shielding_confirming.PNG)
![confirmed](https://cdn.discordapp.com/attachments/406558417386471424/551825332471201818/shielding_confirmed.PNG)
7. You can now send your rewards to a t-address, such as your ZelCore light wallet or other holding address you wish. Go to "Send cash", select the z-address, enter in the sending details and select "Send".
![send to t-addy](https://cdn.discordapp.com/attachments/406558417386471424/551825320802648079/send_to_t_addy.PNG)
