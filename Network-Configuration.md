# Network Configuration

## Default Settings

| Parameter | Value | Defined In |
|-----------|-------|-----------|
| IP Address | `192.168.3.100` | `eth.h` → `ETH_IP` |
| Subnet Mask | `255.255.255.0` | `eth.h` → `ETH_SUBNET` |
| Gateway | `192.168.3.1` | `eth.h` → `ETH_GATEWAY` |
| MAC Address | `00:08:DC:12:34:56` | `eth.h` → `ETH_MAC` |
| UDP Port | `5001` | `eth.h` → `ETH_UDP_PORT` |
| DHCP | Disabled (static) | Hardcoded |

## Changing Network Settings

Network settings are compile-time constants in `Core/Inc/eth.h`:

```c
#define ETH_IP          {192, 168, 3, 100}
#define ETH_SUBNET      {255, 255, 255, 0}
#define ETH_GATEWAY     {192, 168, 3, 1}
#define ETH_MAC         {0x00, 0x08, 0xDC, 0x12, 0x34, 0x56}
#define ETH_UDP_PORT    5001
```

To change any setting:
1. Edit `eth.h`
2. Rebuild the firmware
3. Reflash the device

> There is no runtime configuration for network settings. This is intentional to keep the firmware simple and deterministic.

## PC Network Setup

Your PC must be on the same subnet as the device. Configure your Ethernet adapter:

| PC Setting | Value |
|------------|-------|
| IP Address | `192.168.3.x` (any value except 100) |
| Subnet Mask | `255.255.255.0` |
| Gateway | `192.168.3.1` (optional) |

### Windows

1. Open `Settings` → `Network & Internet` → `Ethernet`
2. Click `Edit` on your Ethernet adapter's IP settings
3. Set to `Manual`, enable `IPv4`
4. Enter IP: `192.168.3.50`, Subnet: `255.255.255.0`

### Linux

```bash
sudo ip addr add 192.168.3.50/24 dev eth0
sudo ip link set eth0 up
```

## Verifying Connectivity

Ping the device:

```bash
ping 192.168.3.100
```

If ping succeeds, the W5500 is initialized and responding. You can then send SLCAN commands via UDP.

## W5500 Socket Configuration

The firmware uses a single UDP socket (socket 0) with 2 KB TX and 2 KB RX buffers:

```c
uint8_t txsize[8] = {2, 2, 2, 2, 2, 2, 2, 2};
uint8_t rxsize[8] = {2, 2, 2, 2, 2, 2, 2, 2};
```

The W5500 has 16 KB total TX and 16 KB total RX buffer memory, distributed equally across all 8 sockets. Only socket 0 is used.

## Multiple Devices on the Same Network

If running multiple ETH_CANable devices, each must have a unique IP and MAC. Edit `eth.h` for each device before flashing:

| Device | IP | MAC |
|--------|----|-----|
| Device 1 | `192.168.3.100` | `00:08:DC:12:34:56` |
| Device 2 | `192.168.3.101` | `00:08:DC:12:34:57` |
| Device 3 | `192.168.3.102` | `00:08:DC:12:34:58` |

---

[← Back to Home](Home)
