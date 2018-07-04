
### Where Can I Get A Wallet?
We currently have GUI & Console Wallets for Windows, Mac and Linux/Ubuntu. But also a Webwallet for simpler tasks and easy access.<br>
<https://safecoin.org/wallets> <<--- *GUI and Console Wallets*<br>
<https://wallet.safecoin.org> <<--- *Web Wallet*

### How Do I Update My Windows Wallet?
If you have Version 0.27x you can just replace it with the new.
However, if you have 0.26 or older version please follow the guide, and note that there are 2 folders. One named "**safecoin**" and another "**safewallet**".<br>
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


