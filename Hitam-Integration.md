# Hitam Integration

The ETH_CANable was originally designed for the **Hitam** robot motor control system, which uses CANopen-based communication with Elmo Solo Guitar motor drives.

## System Architecture

```
 ┌──────────┐     UDP      ┌──────────────┐     CAN Bus     ┌──────────────┐
 │   PC     │◄────────────►│ ETH_CANable  │◄───────────────►│ Elmo Drives  │
 │ (Python) │  192.168.3.x │ STM32+W5500  │  500 Kbit/s     │ (CANopen)    │
 └──────────┘              └──────────────┘                  └──────────────┘
```

## CAN Frame Definitions

### SYNC Frame (PC → CAN)

| Field | Value |
|-------|-------|
| CAN ID | `0x080` |
| DLC | 0 |
| SLCAN | `0t0800\r` |

CANopen synchronization trigger. Broadcast on the CAN bus to synchronize all nodes.

### Command Frame (PC → CAN)

| Field | Value |
|-------|-------|
| CAN ID | `0x200` |
| DLC | 8 |
| SLCAN | `0t20081A....\r` |

**Payload format (8 bytes):**

| Byte | Field | Description |
|------|-------|-------------|
| 0 | `node_mask` | Bitmask of target nodes |
| 1-2 | `kanan` | Speed (14-bit) + sign (bit 6) + enable (bit 7) |
| 3-4 | `kiri` | Speed (14-bit) + sign (bit 6) + enable (bit 7) |
| 5-6 | `kicker` | Speed (14-bit) + sign (bit 6) + enable (bit 7) |
| 7 | (unused) | Reserved |

**Speed encoding per 2-byte field:**

```
Byte N:   [speed_low_7:0]
Byte N+1: [enable][sign][speed_high_13:8]
```

- `speed`: 14-bit absolute value (0-16383)
- `sign`: 1 = negative
- `enable`: 1 = motor enabled

### Node Mask Bits

| Bit | Node | ID |
|-----|------|----|
| 1 | KANAN (right motor) | 0x02 |
| 2 | SUSPENSION_KANAN | 0x04 |
| 3 | KIRI (left motor) | 0x08 |
| 4 | KICKER | 0x10 |
| 5 | SUSPENSION_KIRI | 0x20 |

### TPDO Feedback Frame (CAN → PC)

| Field | Value |
|-------|-------|
| CAN ID | `0x180 + node_id` |
| DLC | 4 |
| SLCAN | `1t188401020304\r` (example: kiri node) |

**Payload format (4 bytes):**

| Bytes | Field | Type | Description |
|-------|-------|------|-------------|
| 0-1 | `encoder` | int16 LE | Encoder position/velocity |
| 2-3 | `current` | int16 LE | Motor current (mA) |

## Python Example: Send Motor Command

```python
import socket
import struct

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 0))
sock.settimeout(1.0)
TARGET = ("192.168.3.100", 5001)

# Configure channel 0 at 500K
sock.sendto(b"0S6\r0O\r", TARGET)

def build_command(node_mask, speeds, enables):
    """Build 8-byte Hitam command payload."""
    data = [0] * 8
    data[0] = node_mask
    for i, (spd, ena) in enumerate(zip(speeds, enables)):
        spd_abs = abs(spd) & 0x3FFF
        sign_bit = 0x40 if spd < 0 else 0x00
        base = 1 + i * 2
        data[base] = spd_abs & 0xFF
        data[base + 1] = ((spd_abs >> 8) & 0x3F) | sign_bit | ((ena & 1) << 7)
    return data

def slcan_tx(ch, can_id, dlc, data):
    cmd = f"{ch}t{can_id:03X}{dlc}"
    for b in data[:dlc]:
        cmd += f"{b:02X}"
    return (cmd + "\r").encode()

# Send SYNC
sock.sendto(slcan_tx(0, 0x080, 0, []), TARGET)

# Send motor command: kanan=1000, kiri=-500, kicker=0
NODE_KANAN = 0x02
NODE_KIRI = 0x08
NODE_KICKER = 0x10
mask = NODE_KANAN | NODE_KIRI | NODE_KICKER
cmd_data = build_command(mask, [1000, -500, 0], [1, 1, 0])
sock.sendto(slcan_tx(0, 0x200, 8, cmd_data), TARGET)

# Listen for TPDO feedback
while True:
    try:
        data, _ = sock.recvfrom(512)
        text = data.decode("ascii")
        if text[1] == 't':
            can_id = int(text[2:5], 16)
            if 0x180 <= can_id <= 0x1FF:
                node = can_id - 0x180
                payload = bytes.fromhex(text[6:14])
                enc, cur = struct.unpack("<hh", payload)
                print(f"Node 0x{node:02X}: enc={enc} cur={cur}")
    except socket.timeout:
        break

sock.sendto(b"0C\r", TARGET)
sock.close()
```

## Typical Control Loop

```python
import time

LOOP_RATE_HZ = 100
PERIOD = 1.0 / LOOP_RATE_HZ

while running:
    t0 = time.time()
    
    # 1. Send SYNC
    sock.sendto(slcan_tx(0, 0x080, 0, []), TARGET)
    
    # 2. Send motor commands
    cmd = build_command(mask, [v_right, v_left, v_kick], [1, 1, 1])
    sock.sendto(slcan_tx(0, 0x200, 8, cmd), TARGET)
    
    # 3. Receive feedback
    # (process in separate thread or non-blocking recv)
    
    # 4. Sleep for remainder of period
    elapsed = time.time() - t0
    if elapsed < PERIOD:
        time.sleep(PERIOD - elapsed)
```

---

[← Back to Home](Home)
