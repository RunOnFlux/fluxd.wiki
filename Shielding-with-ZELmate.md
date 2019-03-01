### This guide was created by Community Moderator DK808. Thanks!
We will update with photos/video soon.
***
## Shielding and why it's necessary
For Zcash and Zcash-forked coins (like ZelCash), freshly minted (coinbase) coins must be shielded to make them spendable. Your ZelNode rewards are received by you as coinbase coin, as they are sent to you directly from each block find. The shielding action will send your coinbase coin to a private address (Z-address) of your choosing, which will shield them. From the Z-address, you can send the shielded coins back to a transparent address (T-address) of your choosing, like your light ZelCash address in ZelCore, and your rewards are now spendable and can Tx anywhere.

This rewards distribution method was selected as it is a completely trustless system; from the moment of the block find, you as the node operator are always in control of your rewards without having to trust an intermediary. For example, there are projects that will shield your rewards for you, but first your rewards must be sent to a specific address that you do not control, the shielding is performed, and the coin is distributed back to you. This method is highly centralized and needing to trust a 3rd party goes against the ethos of the Zel Project. In the future, ZelCore will continually add features to make shielding easier for the operator.

**Note:** Coinbase coins require 100 confirmations from block find to mature. The shielding process will take 2 confirms, and then you can send your rewards to an address of your choosing, which will take another 2 confirms.

***
# Shield your Node rewards with ZELmate

## For Windows

* Open up CMD and change directory to where your zelcash-cli is located. If you don't know enter following command.
    * `dir \zelcash-cli* /s` Give it some time as it will search your computer and will give you the path of the directory it's located.
* Once you have the path enter \
`cd the\path\you\just\got_from_the_last_command` \
**Don't copy the above. Replace with your path.**
* Open up your wallet since the daemon needs to be running in order to use CLI. While you are in your wallet, create a Sapling private address (z_address) as it will be easy on your machine when shielding. If using a sprout z_address to shield you will need at least 4gb ram to do so and could take over 30 sec for it to process compared to a few seconds and 90+% less ram usage when using a sapling z_address. Command to shield is \
`zelcash-cli z_shieldcoinbase "*" "$ZADDR"**Replace $ZADDR` \
with your sapling address replacing `$ZADDR`. The wildcard(*) could be left alone as it will gather all your coinbase to shield. If you only want to shield from a specific address then replace * with the t_address you want to shield coinbase from.
* Once that transaction confirms you can leave it, or send it to a t_address using the z_sendmany command. Here is command to z_sendmany \
`zelcash-cli z_sendmany $ZADDR "[{\"address\": \"$TADDR\", \"amount\": 5.0}]"` \
    * Replace $ZADDR with the z_address you have shielded coinbase to and also replace $TADDR with your t_address you want to send to. Don't forget to also change 5.0 to the amount you want to send.

### Linux users just add `./src/` in front of the commands above. If z_sendmany command doesn't work try it this way.

e.g.:
```
./src/zelcash-cli z_sendmany '$Z_AADY' '[{"address": "$T_ADDY", "amount": 5.0}]'
```
