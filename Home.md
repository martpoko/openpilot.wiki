This branch is dedicated to PQ25BCM cars that use PQ35 components
Tuning values are optimized for 2016 NA/CAN VW JETTA HIGHLINE/SEL

Installation instructions

1. Install base openpilot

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