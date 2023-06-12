# What You Need
* SD Card with `Tiramisu` files and big enough to hold Wii U NAND
* Wii U

* Restoring NAND Backup on Wii U requires additional hardware and micro soldering skills.
Making NAND Backup is always useful, so please do not skip it.
Your NAND Backup is unique to your system. Backups from other consoles won't work.

# Making the NAND Backup
1. Go to `nanddumper` and press A.
2. Use Wii U Gamepad's D-Pad to select these options:
     * Dump SLC: yes
     * Dump SLCCMPT: yes
     * Dump MLC: optional
     * Dump OTP: yes
     * Dump SEEPROM: yes
3. Press A to Start Dumping Process.
4. Power off Wii U. Plug SD Card into PC when dumping is completed.
5. Copy Dumped files over to your PC.
6. Delete files from SD Card to save space.

*If PayloadLoader is already installed into Health and Safety Information app and console is already autobooting it, you do not need to continue following the guide.

Continue to [Installing the PayloadLoader](https://github.com/HyperHaxStudios/HypBrew/wiki/Installing-the-PayloadLoader)