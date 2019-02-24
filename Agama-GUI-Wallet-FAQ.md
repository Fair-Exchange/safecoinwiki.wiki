
#### * [Where can i get a wallet for my device?](#where-can-i-get-a-wallet)
#### * [How do i Update my Windows Wallet?](#how-do-i-update-my-windows-wallet)
#### * [How do i Backup my Wallet and Private Key's?](#how-do-i-backup-my-wallet-and-private-keys)
#### * [How do i Import my Paperwallet to the GUI Wallet?](#how-do-i-import-my-paperwallet-to-the-gui-wallet)
#### * [Error: Unable to Establish RPC Connection](#i-get-this-error-unable-to-establish-rpc-connection)
#### * [Error: Your Wallet.dat is not matching the blockchain, please restart with -reindex...](#i-get-this-error-when-sending-funds-your-walletdat-is-not-matching-the-blockchain-please-restart-the-wallet-with--reindex-param)
#### * [How to Reindex the wallet](#How-to-Reindex-the-Wallet) <br>
<br>

***

### Where Can I Get A Wallet?
We currently have GUI & Console Wallets for Windows, Mac, Linux/Ubuntu & Android. But also a Webwallet for easy access.<br>
**Agama's GUI, and Console Wallets:**  <https://safecoin.org/wallets><br>
**Web Wallet:**  <https://wallet.safecoin.org> <br>
**Android Wallet:**  <https://play.google.com/store/apps/details?id=org.safecoin.safecoinwallet><br>
**Paper Wallet:**  <https://paper.safecoin.org/><br>
**Sources (For Local & Offline Usage):** [Web Wallet](https://github.com/Fair-Exchange/MySafeCoinWallet) | [Paper Wallet](https://github.com/Fair-Exchange/SafeCoin-Paperwallet-Generator/)

### How Do I Update My Windows Wallet?
In most cases, all you need to do is Overwrite or Install the new wallet over the old one, assuming that you have wallet.dat & Private Key's backed up.<br>
However, For when there is Local errors. Or when large Security Patches has been made to the Network that requires a Fresh Install, please follow the guide.
And note that there are 2 folders. One named "**safecoin**" and another "**safewallet**".<br>
**#** Backup/Copy **wallet.dat** from "*C:\Users\Your-Windows-Username\AppData\Roaming\Safecoin*" to a safe location<br>
**#** Delete the 2 folders named "**safecoin**" and "**safewallet**" in "*C:\Users\Your-Windows-Username\AppData\Roaming*" <br>
**#** [Download](https://github.com/Fair-Exchange/safewallet/releases) and extract the new wallet to where you want it to be (for instance a folder on the Desktop for easy access). <br>
**#** Open the folder you just extracted and right-click **Safewallet.exe** and choose "Run as Administrator" <br>
**#** Once the wallet is fully synced, Close it and replace the **wallet.dat** located at "*C:\Users\Your-Windows-Username\AppData\Roaming\Safecoin*" with your backup. You can now use the wallet as usual.

 
### How Do I Backup My Wallet And Private Keys?
**KEY's:** Start the wallet and let it sync, then go to the Receive tab and click the "..." next to each address in the list and select "Copy Priv Key (WIF)". Paste each key into a Text document and save it/print to a couple of places for safekeeping.<br>
**wallet.dat:** Close the wallet and navigate to *"C:\Users\Your-Windows-Username\AppData\Roaming\Safecoin"* Copy "wallet.dat" to a couple of places for safekeeping.
 
### How Do I Import My Paperwallet To The GUI-Wallet?
First [Download](https://github.com/Fair-Exchange/safewallet/releases) the latest wallet for your OS<br>
**#** Open it and let it sync to 100% <br>
**#** Click the Import button and scroll down to "WIF (Wallet Import Format)" <br>
**#** Enter Your key(s) and flip the "Trigger Rescan" to ON <br>
**#** Click the "Import and rescan" button and wait for the wallet to import Your addresses and transactions. Restart the wallet before using it

### I Get This Error: "Unable to establish RPC Connection"
This usually occurs when the Firewall and/or Antivirus is blocking the traffic.
To solve this you need to allow the Wallet in the Firewall, and make an exception in the Antivirus or Windows Defender and reboot the computer.
If that dont solve the problem, you can disable RPC in the wallet settings. Click on Settings in the top right corner of the wallet, click on "App config (config.Json)" and then "Disable RPC". Click on "Save app config" and restart the wallet.

### I get this error when sending funds: "Your wallet.dat is not matching the blockchain. Please restart the wallet with -reindex param"
This is a common issue amongst many coins and is caused by having many small transactions going to the wallet-address (like Mining to it without setting a minimum payout amount on the pool). This causes the send buffer to be reduced. 
<br>**Short-Term Solution:** Consolidate the wallet by sending several smaller funds to yourself, and gradually increase those amounts until you can send everything in 1 go without errors.
<br>**Long-Term Solution:** Check the pool settings or ask the Pool Operator to set a higher payout threshold.
Some people prefer to mine to 1 address, and then transfer the funds to address No 2 like once a week/month, and use that as their main trading/sending address to avoid this issue completely.

### How to Reindex the Wallet
In some cases you need to re-index the blocks that are saved on the Hard drive. It could for instance be because of a major upgrade or fork, but also because the wallet was not closed properly. 
1. Start the Safewallet. On the first screen, Click the **Activate Coin** button.
2. Select **Safecoin [SAFE]** in the list and Click on the **Native Mode** button.
3. Select **Deamon Param: Reindexing blocks from disk** and click on **Activate Coin** <br>
This procedure can take several hours. <br>
**DO NOT CLOSE THE WALLET DURING REINDEX** <br><br>
<a href="https://github.com/Fair-Exchange/safecoinwiki/blob/master/Guides/reindex-wallet.gif" target="_blank"><img src="https://github.com/Fair-Exchange/safecoinwiki/blob/master/Guides/reindex-wallet.gif" 
width="630" height="419" border="10" /></a>