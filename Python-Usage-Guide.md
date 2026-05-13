# Python Usage Guide

This page shows how to communicate with the ETH_CANable device from Python using UDP sockets.

## Requirements

- Python 3.6+
- No external packages required (uses built-in `socket` module)
- PC network adapter configured to `192.168.3.x` subnet (see [Network Configuration](Network-Configuration))

## Basic Setup

```python
import socket

# Create UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 0))     # OS picks a free local port
sock.settimeout(1.0)           # 1 second receive timeout

TARGET = ("192.168.3.100", 5001)
```

## Complete Session Example

```python
import socket
import time

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 0))
sock.settimeout(1.0)
TARGET = ("192.168.3.100", 5001)

# 1. Check firmware version
sock.sendto(b"V\r", TARGET)
print(sock.recvfrom(256))    # ('ETH_CANable v1.0\r', ...)

# 2. Configure channel 0: 500 Kbit/s
sock.sendto(b"0S6\r", TARGET)

# 3. Open channel 0
sock.sendto(b"0O\r", TARGET)
time.sleep(0.1)

# 4. Send a standard CAN frame
#    ID=0x200, DLC=8, Data=0102030405060708
sock.sendto(b"0t20081122334455667788\r", TARGET)

# 5. Receive frames (from bus or loopback)
try:
    data, addr = sock.recvfrom(512)
    print(f"Received: {data}")
except socket.timeout:
    print("No response")

# 6. Close channel
sock.sendto(b"0C\r", TARGET)
sock.close()
```

## Sending CAN Frames

### Standard Data Frame (11-bit ID)

```python
# Format: <ch>t<ID:3hex><DLC:1hex><DATA:DLC*2hex>\r
sock.sendto(b"0t1234DEADBEEF\r", TARGET)
#              │ │   │ │       └─ terminator
#              │ │   │ └─────── 4 data bytes
#              │ │   └───────── DLC=4
#              │ └───────────── ID=0x123
#              └─────────────── channel 0
```

### Extended Data Frame (29-bit ID)

```python
# Format: <ch>T<ID:8hex><DLC:1hex><DATA:DLC*2hex>\r
sock.sendto(b"0T1234567881122334455667788\r", TARGET)
```

### Remote Frame

```python
# Standard remote: <ch>r<ID:3hex><DLC:1hex>\r
sock.sendto(b"0r2000\r", TARGET)

# Extended remote: <ch>R<ID:8hex><DLC:1hex>\r
sock.sendto(b"0R123456780\r", TARGET)
```

## Receiving CAN Frames

```python
# Blocking receive with timeout
try:
    data, addr = sock.recvfrom(512)
    text = data.decode("ascii")
    # text example: "0t1234DEADBEEF\r"
    
    ch = int(text[0])           # channel: 0 or 1
    frame_type = text[1]        # 't', 'T', 'r', 'R'
    
    if frame_type in ('t', 'r'):
        can_id = int(text[2:5], 16)     # 3-digit hex
        dlc = int(text[5], 16)
        data_hex = text[6:6+dlc*2]
    else:  # 'T' or 'R'
        can_id = int(text[2:10], 16)    # 8-digit hex
        dlc = int(text[10], 16)
        data_hex = text[11:11+dlc*2]
    
    data_bytes = bytes.fromhex(data_hex)
    print(f"Ch{ch} ID=0x{can_id:X} DLC={dlc} Data={data_bytes.hex()}")
    
except socket.timeout:
    print("No frame received")
```

## Multi-Command Datagrams

You can batch multiple commands in a single UDP datagram:

```python
# Configure and open both channels in one packet
sock.sendto(b"0S6\r1S6\r0O\r1O\r", TARGET)
```

## Dual-Channel Usage

```python
# Open both channels at different bitrates
sock.sendto(b"0S6\r", TARGET)    # ch0 = 500K
sock.sendto(b"1S8\r", TARGET)    # ch1 = 1M
sock.sendto(b"0O\r", TARGET)
sock.sendto(b"1O\r", TARGET)
time.sleep(0.1)

# Send on channel 0
sock.sendto(b"0t1234DEADBEEF\r", TARGET)

# Send on channel 1
sock.sendto(b"1t4564AABBCCDD\r", TARGET)

# Receive from either channel
data, _ = sock.recvfrom(512)
# Response will be prefixed with '0' or '1' indicating source channel
```

## Internal Loopback Testing

For testing without physical CAN hardware:

```python
# Set loopback mode before opening
sock.sendto(b"0S6\r", TARGET)
sock.sendto(b"0L\r", TARGET)    # internal loopback
sock.sendto(b"0O\r", TARGET)
time.sleep(0.1)

# Frame will echo back through internal loopback
sock.sendto(b"0t1234DEADBEEF\r", TARGET)
data, _ = sock.recvfrom(512)
print(data)    # b'0t1234DEADBEEF\r'
```

## Error Checking

```python
# Read error register
sock.sendto(b"E\r", TARGET)
data, _ = sock.recvfrom(256)
# Example: b'E 00000000\r' (no errors)
# Example: b'E 00000008\r' (RX FIFO overflow)
```

## Helper: Build SLCAN Frame

```python
def slcan_tx_std(ch, can_id, dlc, data_bytes):
    """Build SLCAN standard TX command."""
    cmd = f"{ch}t{can_id:03X}{dlc}"
    for b in data_bytes[:dlc]:
        cmd += f"{b:02X}"
    cmd += "\r"
    return cmd.encode()

# Usage
frame = slcan_tx_std(0, 0x200, 8, [0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08])
sock.sendto(frame, TARGET)
```

---

[← Back to Home](Home)
