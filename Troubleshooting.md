Let's discuss the commonly faced errors and how to fix them here.

## Linux
### - Downloads not initializing
**The Problem** <br>
Main.py, aria2c and gulp serve; all three were working correctly but the downloads that were being added were not initializing even when the admin clicked on the 'Start' button. <br>
**Solution** <Br>
Some modules necessary for Main.py that were maybe responsible for starting downloads were missing, eg: `websocket-client`. To solve this, just install the module using pip, eg: `pip3 install websocket-client`