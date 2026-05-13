# SLCAN Parser

**Files:** `slcan.c` / `slcan.h`

The SLCAN parser is the protocol engine that converts between ASCII SLCAN commands (from/to Ethernet) and binary CAN frames (from/to the FDCAN peripherals). It handles both directions: parsing incoming commands into CAN TX operations, and serializing received CAN frames into ASCII responses.

## Constants

```c
#define SLCAN_MTU          32    // Max SLCAN message length in bytes
#define SLCAN_STD_ID_LEN    3    // Hex digits for 11-bit standard ID
#define SLCAN_EXT_ID_LEN    8    // Hex digits for 29-bit extended ID
#define FW_VERSION_STR     "ETH_CANable v1.0\r"
```

## Command Parsing — `slcan_parse_str(buf, len)`

This function processes a single SLCAN command (without the trailing `\r`).

### Channel Prefix Detection

```c
if (buf[0] == '0' || buf[0] == '1')
{
    ch = buf[0] - '0';    // channel 0 or 1
    cmd_offset = 1;        // skip the prefix
}
```

Commands starting with `0` or `1` are directed to that specific channel. Global commands (`V`, `E`) have no prefix.

### Hex Conversion

Before parsing frame data, all ASCII hex characters after the command byte are converted in-place:

```c
'a'-'f' → 10-15
'A'-'F' → 10-15
'0'-'9' → 0-9
```

### Command Dispatch

| Command | Action | Returns |
|---------|--------|---------|
| `O` | `can_enable(ch)` — open channel | 0 |
| `C` | `can_disable(ch)` — close channel | 0 |
| `L` / `l` | `can_set_loopback(ch)` — internal loopback | 0 |
| `S` + digit | `can_set_bitrate(ch, bitrate)` — set speed | 0 |
| `M` / `m` + `0`/`1` | `can_set_silent(ch, val)` — normal/silent mode | 0 |
| `A` / `a` + `0`/`1` | `can_set_autoretransmit(ch, val)` — enable/disable | 0 |
| `V` | Transmit firmware version string via Ethernet | 0 |
| `E` | Transmit 32-bit error register (hex) via Ethernet | 0 |
| `t` | Parse and transmit standard data frame (11-bit ID) | 0 |
| `T` | Parse and transmit extended data frame (29-bit ID) | 0 |
| `r` | Parse and transmit standard remote frame | 0 |
| `R` | Parse and transmit extended remote frame | 0 |

### Frame Parsing (t/T/r/R)

For data and remote frame commands, the parser:

1. **Determines ID type** — `t`/`r` = standard (3 hex digits), `T`/`R` = extended (8 hex digits)
2. **Extracts CAN ID** — reads hex nibbles and shifts into `frame_header.Identifier`
3. **Extracts DLC** — single hex digit, validated ≤ 8
4. **Extracts data bytes** — for data frames only, reads `DLC × 2` hex nibbles
5. **Queues the frame** — calls `can_tx(ch, &frame_header, frame_data)`

### Default TX Header Fields

```c
frame_header.ErrorStateIndicator = FDCAN_ESI_ACTIVE;
frame_header.BitRateSwitch = FDCAN_BRS_OFF;
frame_header.FDFormat = FDCAN_CLASSIC_CAN;
frame_header.TxEventFifoControl = FDCAN_NO_TX_EVENTS;
frame_header.MessageMarker = 0;
```

All frames are transmitted as **classic CAN** (no FD, no BRS).

## Frame Serialization — `slcan_parse_frame(buf, header, data, ch)`

Converts a received CAN frame into an ASCII SLCAN string for Ethernet transmission.

### Output Format

```
<ch><type><ID><DLC><DATA>\r
```

- `ch` — channel number as ASCII (`'0'` or `'1'`)
- `type` — `t` (standard data), `T` (extended data), `r` (standard remote), `R` (extended remote)
- `ID` — 3 hex digits (standard) or 8 hex digits (extended)
- `DLC` — single hex digit
- `DATA` — `DLC × 2` hex digits (data frames only)

### Serialization Steps

1. Write channel prefix (`'0' + ch`)
2. Write frame type (`t`/`T`/`r`/`R`) — uppercase for extended ID
3. Write CAN ID as hex nibbles (most significant first)
4. Write DLC as single digit
5. Write data bytes as hex pairs (data frames only)
6. Convert all numeric nibbles from binary to ASCII hex (`0-9` → `'0'-'9'`, `10-15` → `'A'-'F'`)
7. Append `\r` terminator

Returns the total message length in bytes.

### Example Conversions

| CAN Frame | SLCAN String |
|-----------|-------------|
| Ch0, Std ID=0x123, DLC=4, Data=DEADBEEF | `0t1234DEADBEEF\r` |
| Ch1, Ext ID=0x12345678, DLC=8, Data=... | `1T1234567881122334455667788\r` |
| Ch0, Std Remote ID=0x200, DLC=0 | `0r2000\r` |

---

[← Back to Home](Home)
