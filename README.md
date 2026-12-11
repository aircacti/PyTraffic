# PyTraffic

A lightweight Python-based network traffic monitor that detects connections to configured unsafe domains and notifies the user when suspicious traffic is detected.

## Features

- **Network Monitoring** – Captures and monitors network packets in real time.
- **Domain Detection** – Resolves configured domains and checks their associated IP addresses against network traffic.
- **Notifications** – Displays alerts when a potentially unsafe connection is detected.
- **Custom Configuration** – Manage monitored domains through a simple JSON configuration file.
- **Network Interface Selection** – Choose which network interface to monitor.

## Requirements

- Python 3
- Administrator privileges
- Required libraries: `plyer`, `psutil`, `scapy`

## Installation

Install the required dependencies:

```bash
pip install plyer psutil scapy
```

## Usage

Run the application with administrator privileges:

```bash
py Main.py
```

Select the network interface you want to monitor when prompted.

## Configuration

Edit `config.json` to specify which domains should be monitored:

```json
{
    "unsafe_domains": [
        "example.com",
        "wp.pl"
    ]
}
```

PyTraffic automatically creates a default configuration if one does not exist.

---

**Built with Python.**
