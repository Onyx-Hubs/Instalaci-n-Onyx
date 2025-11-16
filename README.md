Onyx Installation Guide

FASTBOOT METHOD

1.- Flash the provided recovery image and vendor boot image via fastboot using "fastboot flash recovery recovery.img" & "fastboot flash vendor_boot vendor_boot.img"
2.- Reboot to recovery using either volume + and power button combo or via fastboot command
3.- Navigate to Apply Update > Apply from ADB
4.- adb sideload the lineage zip using "adb sideload ROM.zip"
5.- Factory reset/format data
6.- Reboot to system
7.- In case you want to use your own google apps package MindTheGapps is recomended, you can install this by rebooting back into recovery after step 4

OFOX RECOVERY

1.- Carefully read the Ofox Recovery installation guide (No Test for me)
