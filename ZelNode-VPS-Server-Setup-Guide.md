## BETA BETA BETA - In Progress

### Many thanks to Zel Community Member **_Marrych_** for compiling this guide.

***
In case you don't want to build from source: \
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
**_Source Branch:_**\
https://github.com/zelcash/zelcash/tree/beta_nodes

***

# Detailed Build & Setup Steps 
### (ZelNode VPS/Server side build and setup process)
Steps below are using Ubuntu 16. If you use Ubuntu 18 the steps will be very similar but could have slight differences.
***

**Your VPS/server should be setup at this point. You can follow OrthoReb's guide for creating a DigitalOcean Droplet. For other VPS providers, follow their setup instructions and use either the dashboard console or sign into your VPS with a terminal, like Putty. Create a non-root user:**
* `$ adduser ANYNAME`
* Enter your new password
* Click enter through the user info, then `Y` to confirm.
* `$ usermod -aG sudo ANYNAME`
* `$ su ANYNAME`
* Enter ANYNAME's password

***
### Build the daemon from source, configure and sync the daemon, configure ZelNode
> Steps 1-7 are for building from source. If you download the pre-compiled binaries, skip to step 8.

1. `$ sudo apt-get update && sudo apt-get upgrade -y`
2. `$ sudo reboot -n`, allow system 60 seconds to reboot, then log back into VPS via console or terminal program.
3. `$ sudo apt-get install build-essential pkg-config libc6-dev m4 g++-multilib \` \
`autoconf libtool ncurses-dev unzip git python python-zmq \` \
`zlib1g-dev wget curl bsdmainutils automake nano`
4. `$ git clone https://github.com/zelcash/zelcash.git`
5. `$ cd zelcash`
6. `$ git checkout beta_nodes`
7. `$./zcutil/build.sh -j$(nproc)`  Wait for build to finish (will take a while).
8. Copy, paste, and execute each line separately.\
```$ mkdir ~/.zelcash```\
```$ echo "rpcuser=username" >> ~/.zelcash/zelcash.conf```\
```$ echo "rpcpassword=`head -c 32 /dev/urandom | base64`" >> ~/.zelcash/zelcash.conf```\
```$ echo "rpcallowip=127.0.0.1" >> ~/.zelcash/zelcash.conf```\
```$ echo "listen=1" >> ~/.zelcash/zelcash.conf```\
```$ echo "server=1" >> ~/.zelcash/zelcash.conf```\
```$ echo "daemon=1" >> ~/.zelcash/zelcash.conf```\
```$ echo "logtimestamps=1" >> ~/.zelcash/zelcash.conf```\
```$ echo "testnet=1" >> ~/.zelcash/zelcash.conf```\
```$ echo "txindex=1" >> ~/.zelcash/zelcash.conf```\
```$ echo "addnode=testnetnodes.zel.cash" >> ~/.zelcash/zelcash.conf```
9. `$ ./zcutil/fetch-params.sh`
10. `$ ./src/zelcashd` Allow the daemon time to sync.
11. `$ ./src/zelcash-cli stop`
### Now is the time to set up your Control Wallet. The process will have you generate your zelnode private key (not the same as your collateral address private key), and the zelnode priv key is needed for the following steps. Come back here after setting up your Control Wallet. 
[ZelCore Control Wallet](https://github.com/zelcash/zelcash/wiki/ZelNode-Control-Wallet-Guide-%7C-ZelCore) \
[Swing Control Wallet](https://github.com/zelcash/zelcash/wiki/ZelNode-Control-Wallet-Guide-%7C-Swing) \
[CLI Control Wallet](https://github.com/zelcash/zelcash/wiki/ZelNode-Control-Wallet-Guide-%7C-CLI) \
12. `$ sudo nano ~/.zelcash/zelcash.conf`
13. Add any lines from below that are not in your zelcash.conf file. \
```
rpcuser=type a random long username
rpcpassword=type a random long password
rpcallowip=127.0.0.1
zelnode=1
zelnodeprivkey=YOURZELNODEPRIVATEKEY
listen=1
server=1
daemon=1
externalip=your VPS/server ip (no port)
bind=your VPS/server ip (no port)
```
14. `CTRL+X`, then `Y` to exit and save your zelcash.conf file.
15. `$ ./src/zelcashd` Allow time for the daemon to sync. You can check the block height with `./src/zelcash-cli getinfo` and check the height against the block explorer (testnetnodes.zel.cash). Daemon is synced when block heights match. 
16. `$ ./src/zelcash-cli startzelnode local false` \
You have activated the ZelNode on the VPS/Server. \
**If the ZelNode outputs "Hot Node" warning, start ZelNode in your Control Wallet, then perform the above step to start ZelNode on your VPS/server. It can take 15 confirmations for your control wallet start command to process.** 
17. Now start the ZelNode in your Control Wallet following instructions from the Control Wallet wiki for your selected wallet platform.\
**If your control wallet outputs "successful" for starting the ZelNode, don't try to start it again. Start your ZelNode on your VPS/server until receiving a "successful" message.**
**It takes 15 confirmations for your ZelNode output to confirm.**
### The ZelNodes take time to activate on the network. Your Node should show up as status "Pre_Enabled" within 20 minutes. The status will change to "Enabled" within 2-3 hours.