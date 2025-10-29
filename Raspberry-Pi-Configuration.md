The CSIModule package includes a dedicated configuration widget for running the web interface on Raspberry Pi OS.
### Prerequisites
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) is installed.
- A stable WiFi network with internet access is avaliable.
- CSIModule repository is cloned on local computer.
- Python 3.10+ is installed.

## 1. Flashing the Raspberry Pi
Use Raspberry Pi Imager (v1.8+) to flash a Raspberry Pi (4/5/Zero) using either a micro SD card, or preferably an SSD if your device supports it. When flashing, follow this checklist:
- [ ] Choose Raspberry Pi OS Lite (64-bit)
- [ ] After selecting Next, Edit OS Settings:
  - [ ] Set a username and password. This username will be important
  - [ ] Configure wireless LAN and set locale settings
  - [ ] In the `Services` tab, Enable SSH, and use password authentication.

You may save and apply these settings to flash your drive. 

## 2. Applying Custom Configuration
In the `pi` directory of the `CSIModule` repository, a python tool is included to generate a configuration file. Run the following commands to run the wizard.
```bash
cd CSIModule/pi
python3 configure_pi.py
```
In the wizard enter the following information:
|Field|Description|
|---|---|
|Username|The username you created in the Raspberry Pi Imager OS Customization|
|Hotspot SSID|The name of the network the configured device should broadcast|
|Hotspot Password|The password required to join the device's network|
|GitHub Repository|The URL of this repository (**you do not need to change this**)|
|Clone Path|The installation location of this repository (**you do not need to change this**)|

When you are satisfied with the configuration details, press the `Generate rc.local` button and close the wizard. 

Mount the `rootfs` partition of the drive flashed from Imager. Copy the generated `rc.local` file (in the `CSIModule/pi` directory to the `etc/` directory in the `rootfs` drive.

> [!NOTE]
> You may need administrative or super-user privileges to create the file in the `rootfs/etc` directory.

You may now eject the drive from your computer. 

## 3. First Boot
Raspberry Pi OS will boot like normally and connect to the WiFi network you specified in Part 1. Installation of the CSIModule web UI will then be performed on this network. When setup is complete, the Raspberry Pi will reconfigure its WiFi interface to broadcast the network defined in Part 2. Please allow up to two minutes for this process to complete. You will know setup is complete when the WiFi SSID specified in Part 2 is visible from your computer's WiFi settings. 

> [!WARNING]
> Setup is only run once. Do not power down the Pi during this initial boot or you may need to redo Parts 1 & 2.

## 4. Accessing the Web UI
First, connect to the WiFi network configured in Part 2. To access the Web UI, enter the following address in your web browser.

```
http://10.42.0.1:5000
```