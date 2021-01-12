This branch is dedicated to PQ25BCM cars that use PQ35 components

Tuning values are optimized for 2016 NA/CAN VW JETTA HIGHLINE/SEL

To install this branch
1. Install base openpilot
-enable community features
-enable ssh
2. Downgrade NEOS to 14 (only needed if NEOS 15 already installed aka openpilot 0.7.10-0.8.x)
> cd /data && rm -rf openpilot && git clone -b release2 https://github.com/jyoung8607/openpilot && cd /data/openpilot/installer/updater && rm update.json && wget https://cdn.discordapp.com/attachments/538741329799413760/774123747257876480/update.json && reboot
3. 