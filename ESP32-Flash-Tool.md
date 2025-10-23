# ESP32 CSI Flash Tool

A streamlined Docker-based solution for configuring and flashing ESP32 modules as CSI (Channel State Information) receivers or senders. This tool simplifies the process of building and deploying ESP32 CSI applications with a simple command-line interface.

## Features

- :whale: **Docker-based**: Completely containerized with ESP-IDF toolchain
- :rocket: **Simple CLI**: Single command to configure and flash ESP32 modules
- :gear: **Flexible Configuration**: Command-line options
- :bar_chart: **Rich Output**: Terminal output with progress indicators

## Quick Start

### 1. Build the Docker Image

```bash
./flash_csi_docker.sh <port> <target> <rx|tx>
```

### 2. Flash a CSI Receiver

```bash
./flash_csi_docker.sh /dev/ttyACM0 exp32c3 rx
```

### 3. Flash a CSI Sender

```bash
./flash_csi_docker.sh /dev/ttyACM1 esp32c3 tx
```

## Installation

### Prerequisites

- Docker and Docker Compose
- Linux host with USB access to ESP32 devices
- ESP32 development boards (ESP32, ESP32-S3, ESP32-C6, etc.)

### Setup

1. Clone this repository:
```bash
git clone <repository-url>
cd CSIModule
```

3. Verify installation:
```bash
./flash_csi_docker.sh
```
### Supported ESP32 Targets

- `esp32` - Original ESP32
- `esp32s3` - ESP32-S3
- `esp32c6` - ESP32-C6 (default)
- `esp32c5` - ESP32-C5


## Troubleshooting

### Common Issues

**Permission denied for /dev/ttyUSB***
```bash
# Add user to dialout group
sudo usermod -aG dialout $USER
# Log out and back in, or use:
newgrp dialout
```

**Docker permission denied**
```bash
# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker
```

**No serial ports found**
- Check if ESP32 is connected: `lsusb`
- Check if device appears: `ls /dev/tty*`
- Try different USB cable or port

**Build failures**
- Ensure ESP32 target is correct for your hardware
- Check available memory on Docker host
- Try cleaning and rebuilding: `./flash_csi_docker.sh clean && ./flash_csi_docker.sh build`

### Debugging

Enable verbose output:
```bash
# Add debug information
./flash_csi_docker.sh shell
# Inside container:
export ESP_LOG_LEVEL=DEBUG
python /workspace/docker/csi_flash_tool.py receiver --port /dev/ttyUSB0
```

View container logs:
```bash
docker logs esp32-csi-flash
```

### Port Detection Issues

List all USB devices:
```bash
lsusb
```

List all TTY devices:
```bash
ls -la /dev/tty*
```

Check device permissions:
```bash
ls -la /dev/ttyUSB*
```

## Development

### Project Structure

```
CSIModule/
├── esp/                          # ESP32 source code
│   ├── csi_recv/                 # CSI receiver project
│   ├── csi_send/                 # CSI sender project
│   └── flash_csi.sh             # Original flash script
├── docker/                      # Docker-related files
│   ├── csi_flash_tool.py        # Main Python CLI tool
│   └── config_templates.yaml    # Configuration templates
├── Dockerfile                   # Docker image definition
├── docker-compose.yml          # Docker Compose configuration
├── flash_csi_docker.sh         # Main helper script
└── README.md                   # This file
```

### Extending the Tool
TODO

### Contributing

1. Fork the repository
2. Create a feature branch
3. Test your changes with multiple ESP32 targets
4. Submit a pull request

## License

This project is licensed under the terms specified in the LICENSE file.
