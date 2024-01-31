## TroubleShooting

### Base Firmware It Not Up To Date Error
How to fix the "Base [base_num] firmware is not up to date.". This error occurs for general first-time users and those with out-of-date USBXPress driver firmware. 
1. Download and/or check the Delsys Software Utility Tool and ensure that Trigno Base and Trigno Sensor Software are current. There should be green checkmarks on the left side to signify up-to-date software.
2. If the firmware is current, check the USBXpress driver firmware. 
3. Go to Device Manager -> Universal Serial Bus devices -> USBXpress. Right-click the device and go to properties. If the firmware is "2.X.X.X" or "3.X.X.X", it is outdated and needs to be updated. The firmware version should be "6.X.X.X". 
4. Fix 1: Manually Updating Drivers from Device Manager
* Right-click the device and to to "driver".
* Click "Update Driver".
* Click "Browse my computer for drivers."
* Click "Let me pick from a list of available drivers on my computer."
* Make sure that "Show compatible hardware" is selected. 
* Hit the top USBXpress driver option on the top and hit next.
* It should update the driver and follow step 3 to double-check the firmware. 
5. Fix 2: Downloading and Updating Driver via .exe.
* Download the executable from the [link](https://www.dropbox.com/s/tfdhr2jilnv8axv0/USBXpressInstaller_x64.exe?dl=0).
* Install and run the following .exe.
* Follow step 3 to double check the firmware. 
6. Fix 3: Downloading Trigno Discover
* Uninstall USBXpress driver from the device manager. Follow step 3 to get to the device. 
* Right click the device and hit uninstall driver. Follow the instructions on the page to uninstall the driver.
* Follow the following [link](https://delsys.com/support/software/) and download "Trigno Discover". 
* Install software by running the .exe. It should install the updated driver. 
* Follow step 3 and check for the updated driver. 