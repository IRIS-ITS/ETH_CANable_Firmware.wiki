# SLCAN Protocol Reference

This page is the complete command reference for communicating with the ETH_CANable device from a host PC over UDP.

## Transport Layer

- **Protocol:** UDP (connectionless)
- **Device IP:** `192.168.3.100` (default)
- **Device Port:** `5001`
- **Encoding:** ASCII
- **Command terminator:** `\r` (carriage return, 0x0D)

Each UDP datagram can contain **one or more** SLCAN commands separated by `\r`.

## Channel Prefix Extension

Unlike standard SLCAN (which assumes a single CAN channel), ETH_CANable uses a **channel prefix** digit:

```
<channel><command><args>\r
```

- `0` = FDCAN1 (channel 0)
- `1` = FDCAN2 (channel 1)

**Examples:**
```
0O\r          → Open channel 0
1S6\r         → Set channel 1 to 500 Kbit/s
0t1234DEADBEEF\r → TX standard frame on ch0
```

Global commands (`V`, `E`) have **no channel prefix**.

## Command Reference

### Channel Configuration Commands

These must be sent **before** opening the channel with `O`.

| Command | Example | Description |
|---------|---------|-------------|
| `<ch>S<n>` | `0S6\r` | Set bitrate (see table below) |
| `<ch>M0` | `1M0\r` | Set normal mode (default) |
| `<ch>M1` | `1M1\r` | Set silent/bus-monitoring mode |
| `<ch>A0` | `0A0\r` | Disable auto-retransmission (default) |
| `<ch>A1` | `0A1\r` | Enable auto-retransmission |
| `<ch>L` | `0L\r` | Set internal loopback mode |

### Bitrate Settings (`S<n>`)

| `n` | Bitrate |
|-----|---------|
| 0 | 10 Kbit/s |
| 1 | 20 Kbit/s |
| 2 | 50 Kbit/s |
| 3 | 100 Kbit/s |
| 4 | 125 Kbit/s |
| 5 | 250 Kbit/s |
| 6 | 500 Kbit/s |
| 7 | 750 Kbit/s |
| 8 | 1 Mbit/s |

### Channel Control Commands

| Command | Example | Description |
|---------|---------|-------------|
| `<ch>O` | `0O\r` | Open channel — starts CAN peripheral |
| `<ch>C` | `0C\r` | Close channel — stops CAN peripheral |

### Data Frame Commands

| Command | Format | Description |
|---------|--------|-------------|
| `<ch>t<III><L><DD...>` | `0t1234DEADBEEF\r` | TX standard data frame (11-bit ID) |
| `<ch>T<IIIIIIII><L><DD...>` | `0T1234567881122334455667788\r` | TX extended data frame (29-bit ID) |
| `<ch>r<III><L>` | `0r2000\r` | TX standard remote frame (11-bit ID) |
| `<ch>R<IIIIIIII><L>` | `0R123456780\r` | TX extended remote frame (29-bit ID) |

**Field definitions:**

| Field | Length | Description |
|-------|--------|-------------|
| `III` | 3 hex chars | Standard 11-bit CAN ID (000-7FF) |
| `IIIIIIII` | 8 hex chars | Extended 29-bit CAN ID (00000000-1FFFFFFF) |
| `L` | 1 hex char | DLC — data length code (0-8) |
| `DD` | 2 hex chars per byte | Data bytes (L pairs total) |

### Global Commands (No Channel Prefix)

| Command | Example | Response |
|---------|---------|----------|
| `V` | `V\r` | `ETH_CANable v1.0\r` |
| `E` | `E\r` | `E 00000000\r` (8-digit hex error register) |

## Receive Frame Format

When a CAN frame is received on any bus, the firmware sends a UDP datagram to the last-known client:

```
<ch><type><ID><DLC><DATA>\r
```

**Examples:**
```
0t1234DEADBEEF\r     ← Ch0: standard frame, ID=0x123, DLC=4
1T1234567881122334455667788\r  ← Ch1: extended frame, ID=0x12345678, DLC=8
0r2000\r             ← Ch0: standard remote frame, ID=0x200, DLC=0
```

## Command Sequence

Typical session flow:

```
1. Set bitrate:     0S6\r         (500 Kbit/s on ch0)
2. Set mode:        0M0\r         (normal mode — optional, is default)
3. Open channel:    0O\r
4. Send frames:     0t2008AABBCCDDEEFF0011\r
5. Receive frames:  (firmware sends back autonomously)
6. Close channel:   0C\r
```

> **Important:** Configuration commands (`S`, `M`, `A`, `L`) are only accepted while the channel is closed. Send them before `O`.

## Error Register Bitmap

The `E` command returns a 32-bit hex value. See [Error Tracking](Error-Tracking) for the full bitmap.

---

[← Back to Home](Home)
