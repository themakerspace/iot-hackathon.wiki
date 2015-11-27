## Welcome

## Setup Guide
### Prerequisites
1. Windows or Mac Laptop
2. Micro USB Cable
### Install Drivers
Install the NodeMCU Windows or Mac Drivers provided on the memory stick or from the links below. You may need to restart your machine for the driver to be registered.

* http://en.doit.am/CH341SER.zip
* http://www.doit.am/CH341SER_MAC.ZIP

### Install Software
1. Install the Arduino IDE from the memory sticks provided, or from the Arduino website if you are doing this beforehand.
2. Start Arduino and open Preferences window.
3. Enter http://arduino.esp8266.com/stable/package_esp8266com_index.json into Additional Board Manager URLs field. You can add multiple URLs, separating them with commas.
4. Open Boards Manager from Tools > Board menu and install esp8266 platform (and don't forget to select your ESP8266 board from Tools > Board menu after installation).

### Wifi Details
AP Name: GrayHomeLTE

Password: spacious
### Verify
1. Once the NodeMU board is installed using the steps above, select the following settings from the Tools menu,
* Board: NodeMCU 0.9 (ESP-12 Module)
* CPU Frequency: 80Mhz
* Upload Speed: 230400 (or 115200 if that doesn't work)
* Port: cu.wchusbserial1410
2. Go to File -> Examples -> esp8266 -> BlinkWithoutDelay
3. Unplug the device
4. Hold down the Flash button and plug the device back in, and wait a few second
5. Click the Upload button
## What Is The NodeMCU?
### Pinout Diagram