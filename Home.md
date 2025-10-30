Welcome to the CSIModule wiki. Here you will find details on software installation and usage. You can also find details about hardware requirements and assembly.

## Getting Started
### Hardware Requirements
- [Raspberry Pi 5](https://www.digikey.com/en/products/detail/raspberry-pi/SC1431/21658261)
- 2 x [XIAO ESP32-C3 Module](https://www.digikey.com/en/products/detail/seeed-technology-co-ltd/113991054/16652880)
- 2 x [Patch Antenna](https://www.digikey.com/en/products/detail/taoglas-limited/FXP70-07-0053A/2332701)
- [Provided Enclosures](https://github.com/kuederleR/CSIModule/blob/main/CSIModule-RX_TX.step)

### Software Requirements
- Git
- Python 3.10+
- Bash terminal (Linux, Mac, WSL)
- Docker & [Docker Compose](https://docs.docker.com/compose/)

### Step 1: Clone the Repository
```bash
git clone https://github.com/kuederleR/CSIModule.git
```

### Step 2: Flash ESP32 TX/RX
Connect one ESP32 module to your computer, and find its port (/dev/...). Then, flash the device as a transmitter: 
```bash
cd CSIModule
./flash_csi_docker.sh <device_port> esp32c3 tx # Replace <device_port> with the correct port.
```
When the script exits, remove the device and connect a second ESP32 module and find its port. Flash the device as a receiver: 
```bash
cd CSIModule
./flash_csi_docker.sh <device_port> esp32c3 rx # Replace <device_port> with the correct port.
```

### Step 3: Setup the Raspberry Pi
Refer to the [Raspberry Pi Configuration Page](https://github.com/kuederleR/CSIModule/wiki/Raspberry-Pi-Configuration) to setup the raspberry Pi.

### Step 4: Assemble Hardware
Refer to the [Hardware Setup Page](https://github.com/kuederleR/CSIModule/wiki/Hardware-Setup)

### Step 5: Collect CSI Data
Connect to the Raspberry Pi's WiFi network, and access the web portal:

  [http://10.42.0.1:5000/](http://10.42.0.1:5000/)

