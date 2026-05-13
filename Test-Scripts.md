# Test Scripts

Three Python test scripts are included for verifying the ETH_CANable firmware. All scripts use the built-in `socket` module and require no external packages.

## 1. `test_eth_canable.py` — Basic Connectivity

**Purpose:** Verify the device is alive and can process basic SLCAN commands.

**Hardware required:** ETH_CANable connected via Ethernet. No CAN bus needed.

**What it tests:**

| Test | Description |
|------|-------------|
| Firmware version | Sends `V\r`, expects `ETH_CANable v1.0\r` |
| Error register | Sends `E\r`, reads error bitmap |
| Channel config | Configures both channels to 500 Kbit/s |
| Channel open/close | Opens and closes both channels |
| Frame TX commands | Sends standard and extended TX commands |
| Bus listening | Listens for any RX frames for 5 seconds |

**Usage:**
```bash
python test_eth_canable.py
```

**Configuration:**
```python
ETH_CANABLE_IP = "192.168.3.100"
ETH_CANABLE_PORT = 5001
LOCAL_PORT = 5000
```

---

## 2. `test_loopback.py` — Internal Loopback

**Purpose:** Verify CAN frame TX/RX using FDCAN internal loopback mode. No physical CAN bus required.

**Hardware required:** ETH_CANable connected via Ethernet only.

**What it tests:**

| Test Group | Tests |
|------------|-------|
| CH0 internal loopback | Std frame ID=0x123, Std frame ID=0x7FF (DLC=8), Empty frame DLC=0, Extended frame ID=0x12345678 |
| CH1 internal loopback | Std frame ID=0x456, Std frame ID=0x100 (DLC=2), Extended frame ID=0x1ABCDEF0 |
| Burst test | 10 rapid frames on ch0, verifies all are echoed back |

**Test flow:**
1. Verify firmware alive (`V`)
2. Check clean error register (`E`)
3. Configure both channels: 500 Kbit/s, internal loopback (`L`), open
4. Send frames and verify echoed responses match
5. Close channels, check error register

**Usage:**
```bash
python test_loopback.py
```

**Expected output:**
```
  RESULTS: 9/9 tests passed, 0 failed
  ALL TESTS PASSED!
```

---

## 3. `test_hitam_loopback.py` — Application-Level Loopback

**Purpose:** Test with real CAN frame formats from the Hitam robot motor control system.

**Hardware required:** ETH_CANable connected via Ethernet only (uses internal loopback).

**Frame types tested:**

| Frame | CAN ID | DLC | Description |
|-------|--------|-----|-------------|
| SYNC | 0x080 | 0 | CANopen synchronization signal |
| Command | 0x200 | 8 | Motor speed/enable packed data |
| TPDO | 0x180 + node_id | 4 | Encoder + current feedback |

**Node IDs:**

| Node | ID | Hex |
|------|----|-----|
| KANAN | 0x02 | Motor right |
| SUSPENSION_KANAN | 0x04 | Right suspension |
| KIRI | 0x08 | Motor left |
| KICKER | 0x10 | Kicker motor |
| SUSPENSION_KIRI | 0x20 | Left suspension |

**Test groups:**

1. **SYNC frame** — ID=0x080, DLC=0
2. **Hitam command frame** — ID=0x200, DLC=8 with motor speed data
3. **Simulated TPDO feedback** — Motor encoder and current data per node
4. **Suspension nodes** — Suspension motor commands and feedback
5. **Continuous SYNC+CMD cycle** — 10 iterations of SYNC + command burst

**Hitam command payload format:**
```python
data[0] = node_mask
data[1..2] = kanan speed (14-bit + sign + enable)
data[3..4] = kiri speed
data[5..6] = kicker speed
data[7] = unused
```

**TPDO feedback payload format:**
```python
data[0..1] = encoder value (int16, little-endian)
data[2..3] = current value (int16, little-endian)
```

**Usage:**
```bash
python test_hitam_loopback.py
```

---

## Running All Tests

```bash
cd ETH_CANable
python test_eth_canable.py
python test_loopback.py
python test_hitam_loopback.py
```

## Common Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| `socket.timeout` on all commands | Device unreachable | Check Ethernet cable, verify PC IP is `192.168.3.x` |
| Error register shows `0x01` | Peripheral init failed | Check SWD connection, reflash firmware |
| Loopback frames not received | Channel not in loopback mode | Send `L` before `O` |
| Burst test partial pass | Frames dropped due to queue overflow | Normal under extreme burst conditions |

---

[← Back to Home](Home)
