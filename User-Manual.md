# How to use the device

When everything was put together, insert the prepared SD Card into the device. The card should contain the data found in the public_web folder ([here](https://github.com/trlink/LoRaLink/tree/main/LoRaLinkWeb/public_html)).

When the device is unconfigured, it creates an access-point named "LoRaLinkAP", connect to it and go to the administration page (http://192.168.5.1/administration.html). The initial user is "Admin" with an empty password...

Now follow the guide under [Administration](https://github.com/trlink/LoRaLink/wiki/Node-Administration)

When you configured the device, you can create an account from the main page, just go to http://192.168.5.1/ and click on the "register" link. Select a username and password and create the account.

Go back to the main page and enter your login data, you will now see the main user interface: you can write messages, shout out's, vie the map (if you are online or map tiles are on the device).

The device provides a simple menu over the user button: short press switch through the different info screens, long press opens a menu from which you can: 

* turn off the display
* switch off wifi
* stop connecting to the configured WLAN
* enter into the packet radio mode
* send your GPS location

When you are in the menu, you can short press the button to select another menu item or a long press to execute the function...


## Packet Radio Mode

You can temporarily change the device to a packet radio modem, to get this working, you need to install FlexNet and Paxon (under windows). You will find the tools under tools in the build directory...

### Windows

#### FlexNet installation

Copy the flexnet installation from [here](https://github.com/trlink/LoRaLink/tree/main/LoRaLinkWeb/public_html/build/tools) and install it. After installation start the flexctl.exe as administrator and select "Parameters" in the Tools menu:
 
![flexnet](https://github.com/trlink/LoRaLink/assets/57213091/2dde43c2-70b9-4d09-9419-8f1df5669115)

Add a new KISS driver and select the com port and 115200 as baudrate.

The ESP32 will reset, when the port was opened, so you fist need to start flexnet and when flexnet is started, use the user button to start the Packet Radio mode.

After flexnet is running, you can start paxon or any other Packet Radio software...

To leave Packet Radio mode, you need to restart the device.






