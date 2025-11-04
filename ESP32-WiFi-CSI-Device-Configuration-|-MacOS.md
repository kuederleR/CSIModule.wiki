This guide takes you through installing and flashing an ESP32 device for CSI data collection. For additional information, you may reference the official [ESP-IDF Getting Started](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/index.html) page. 

## Installing ESP IDF
### Setup
First, install the necessary tools and clone the repository
``` bash
brew install cmake ninja dfu-util
mkdir -p ~/esp
cd ~/esp
git clone -b v5.5.1 --recursive https://github.com/espressif/esp-idf.git
```
### Board Installation
Next, run the ESP-IDF install script. Here, you run the `install.sh` script and specify which boards to install the tools for. We will be using either the ESP32-C6 or the ESP32-C3, so install both. 
```bash
cd ~/esp/esp-idf
./install.sh esp32c3 esp32c6
```
## Clone CSIModule Repository
To use the packages for this project, clone this repository. This can be done into the `esp` directory we installed the ESP-IDF in earlier.
```bash
cd ~/esp
git clone https://github.com/kuederleR/CSIModule.git
```

## Flashing a Device
To flash a device, you will use the installed ESP-IDF tool in the terminal. Any time you want to use the ESP-IDF (`idf.py`) tool, you must first execute the export script in that terminal.

```bash
cd ~/esp/esp-idf
. ./export.sh
```

Now, find the directory of the project you want to flash. The `CSIModule` package contains a CSI transmitter (`csi_send`) and a CSI receiver (`csi_recv`). The following instructions will work for either. Simply change the directory to whichever project you want to flash.

First, you will clean the project build, then you will build it, and finally flash the project.

Change directory into the project
```bash
cd ~/esp/CSIModule/esp/csi_send # or csi_recv
```

1. Clean project
``` bash
idf.py fullclean
```
1. Set target: this tells esp-idf which device you are using (c3 or c6). If you are not sure, check the top of the ESP32 module.
```bash
idf.py set-target esp32c3 # or esp32c6
```

1. Build from source code
```bash
idf.by build
```

1. Flash the device: make sure you only have one device attached, or you need to specify a port with `-p`.
```bash
idf.py flash
```

## Reading CSI Data in the Command Line
Espressif's ESP-IDF includes a `monitor` tool, which can be used to view the serial data from the ESP32 device. To learn more about this tool and it's commands, view the [Monitor documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-monitor.html0).

To view the CSI data, plug the transmit module into a USB C power supply and connect the receiver to your computer. Then, run the esp-idf export file, navigate to the `csi_recv` project directory, and run the monitor.

```bash
. ~/esp/esp-idf/export.sh
cd ~/esp/CSIModule/esp/csi_recv
idf.py monitor # ctrl+] to exit
```
