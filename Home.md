This branch is dedicated to PQ25BCM cars that use PQ35 components
Tuning values are optimized for 2016 NA/CAN VW JETTA HIGHLINE/SEL

Installation instructions

fastboot by holding Power + vol down

Go to device manager
Find the Android device under Other Devices
Right click on the word Android and choose Update Driver
Choose Browse my computer for drivers 
Choose let me pick from a list of available drivers on my computer
Choose Show all Devices and click next
Choose Have Disk at bottom Right
Choose the file android_winusb 
Choose Android Bootloader Interface and click next 
Choose Yes 
Click Install 

flash.ps1 - right click run in powershell

1. Install base openpilot (custom software url: https://smiskol.com/fork/nelsonjchen/085-repair)

-enable community features
-enable ssh

2. Downgrade to NEOS 14 (only needed if NEOS 15 already installed aka openpilot 0.7.10-0.8.x)

> cd /data && rm -rf openpilot && git clone -b x-archive-release2 https://github.com/jyoung8607/openpilot && cd /data/openpilot/installer/updater && rm update.json && wget https://cdn.discordapp.com/attachments/538741329799413760/774123747257876480/update.json && reboot

3. Install branch 

> cd /data/ && mv openpilot/ backupopenpilotredr && git clone https://github.com/martpoko/openpilot.git -b redragon0.7.9 --recurse-submodules && chmod -R 777 /data/openpilot/ && reboot

4. Now wait for the install to do its thing

 This should take somewhere around 15-30 mins. If you dont see a comma with a progress bar under it for that long start fresh.

5. Disable disengage on gas

> echo -n "0" > /data/params/d/IsDisengageOnGasEnabled