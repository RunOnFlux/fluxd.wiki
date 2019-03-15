### This document describes with pictures how to back up your ZelCore or ZELmate wallets

* [ZelCore lite back up](https://github.com/zelcash/zelcash/wiki/Backup-ZelCore-or-ZELmate#zelcore-portfolio-lite-wallet)
* [ZelCore Full Node back up](https://github.com/zelcash/zelcash/wiki/Backup-ZelCore-or-ZELmate#zelcore-full-node-wallet)
* [ZELmate back up](https://github.com/zelcash/zelcash/wiki/Backup-ZelCore-or-ZELmate#zelmate-swing-full-node-wallet)
* [Encrypted Flashdrive Storage](https://github.com/zelcash/zelcash/wiki/Backup-ZelCore-or-ZELmate#saving-backups-to-encrypted-flashdrivestorage)
***
# ZelCore Portfolio (lite) Wallet
## Your username + password is your backup phrase. Don't share it with anyone
[See encrypted flashdrive section](https://github.com/zelcash/zelcash/wiki/Backup-ZelCore-or-ZELmate#saving-backups-to-encrypted-flashdrivestorage)
### Secure username + password
**Write your username and password EXACTLY as-is on pen and paper. Store in a secure location. This is your only backup option to restore ZelCore.**

### Backup your asset private keys (PK)
**There is a ZelCore wallet master PK, and there are WIF PKs for each asset. WIF stands for "wallet import format". These PKs can be imported to a full node wallet of each asset. Store these securely.**
1. Go to Settings. \
![zelcore settings](https://cdn.discordapp.com/attachments/406558417386471424/556151971745366032/zelcoreLite_walletbackup1.PNG)
2. Select _Asset Management_. \
![asset management](https://media.discordapp.net/attachments/406558417386471424/556151973217435657/zelcoreLite_walletbackup2.PNG)
3. Enter the asset for the PK you wish to view.
4. Click the PK to copy. Paste it to a Notepad txt file.
5. Repeat for all assets you wish to backup. 
6. Print the Notepad file and store securely. 
7. If you saved the file, either backup securely (see below) or delete it completely.

***
# ZelCore Full Node Wallet
[See encrypted flashdrive section](https://github.com/zelcash/zelcash/wiki/Backup-ZelCore-or-ZELmate#saving-backups-to-encrypted-flashdrivestorage)
### Backup your private keys
1. In Full Node, select _Tools_. \
![zelcore tools](https://cdn.discordapp.com/attachments/406558417386471424/556151963176402944/zelcore_walletbackup1.PNG)
2. Then select _Wallet Management_. \
![zelcore wallet management](https://cdn.discordapp.com/attachments/406558417386471424/556151966472863744/zelcore_walletbackup2.PNG)
3. Select the _Click to choose path_ button. This will open a file dialog box.
![zelcore export path](https://cdn.discordapp.com/attachments/406558417386471424/556151968658227211/zelcore_walletbackup3.PNG)
4. In the "Export" section, select the file path and file name for your private key dump. Click _Export_. 
5. **This is a plaintext file. Store it in a secure location.**

### Backup your wallet files
**Perform these steps with the wallet closed** 
1. Navigate to your ZelCash data directory. 
    * **Windows**: `C:\Users\YOURUSERNAME\AppData\Roaming\Zelcash\`
    * **MacOS**: `~/Library/Application Support/zelcash`
    * **Linux**: `~/.zelcash/`
2. Copy all wallet files to a secure location for backup. \
![zelcore data dir](https://cdn.discordapp.com/attachments/406558417386471424/556152478932926474/zelcore_walletbackup4.PNG)
***
# ZELmate (Swing) Full Node Wallet
[See encrypted flashdrive section](https://github.com/zelcash/zelcash/wiki/Backup-ZelCore-or-ZELmate#saving-backups-to-encrypted-flashdrivestorage)
### Back up your wallet file
1. Go to _Wallet -> Backup_. \
![zelmate backup1](https://cdn.discordapp.com/attachments/406558417386471424/556151976102985729/zelmate_walletbackup1.PNG)
2. Choose a file path and filename. Click _Save_. \
![zelmate backup2](https://cdn.discordapp.com/attachments/406558417386471424/556158231651549194/zelmate_walletbackup2.PNG)
3. You will receive a confirmation that your wallet file was backed up to your selected directory. \
![zelmate backup confirm](https://cdn.discordapp.com/attachments/406558417386471424/556152049343922176/zelmate_walletbackup3.PNG)

### Back up your private keys
1. Go to _Wallet -> Export private keys_. \
![zelmate pk dump1](https://cdn.discordapp.com/attachments/406558417386471424/556151972571381760/zelmate_privkeydump1.PNG)
2. Choose a file path and filename. Click _Save_. \
![zelmate pk dump 2](https://cdn.discordapp.com/attachments/406558417386471424/556151974496829469/zelmate_privkeydump2.PNG)
3. You will receive a confirmation that your private key file was backed up to your selected directory.
4. **The private key file is stored in plaintext. Secure the file properly and delete from any location that is not secure, such as your everyday computer.**

***
# Saving Backups to Encrypted Flashdrive/storage
### Best practice is to store your wallet and private key files on multiple secured flashdrives or other storage devices, preferably a flashdrive that is not used regularly. You should create multiple backups (multiple flashdrive).
* You should use an encryption package to secure your flash drive with a long, unique password that you will remember or have written down in a secure location. Examples of encryption software are:
    * [Bitlocker](https://en.wikipedia.org/wiki/BitLocker), built into Windows 10
    * [VeraCrypt](https://www.veracrypt.fr/en/Home.html), which is OSS and can be downloaded for your platform
    * There are other suitable encryption packages
* DYOR on which encryption package is right for your needs
* Ideally, use a flashdrive only for your crypto backups and not backing up other pieces of information.
### Each encryption package has different steps that you can find via Google. General steps are:
1. Format your flashdrive to ensure it is clean.
2. Run your encryption software. Select the flashdrive as the drive to encrypt.
3. Select a unique and strong password. This will be the key to unlocking your flashdrive.
4. Paste your wallet and private key files to the flashdrive.
5. Use the backup options provided by the encryption software in case you forget your password. Store these securely.
