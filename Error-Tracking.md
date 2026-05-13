# Error Tracking

**Files:** `error.c` / `error.h`

The error tracking module maintains a 32-bit bitmap register that records all errors that have occurred since the last reset. Each error is also timestamped.

## Error Definitions

```c
typedef enum _error_t
{
    ERR_PERIPHINIT = 0,        // Bit 0: Peripheral initialization failed
    ERR_ETHTX_BUSY,            // Bit 1: Ethernet TX socket was busy
    ERR_CAN_TXFAIL,            // Bit 2: CAN TX FIFO queue submission failed
    ERR_CANRXFIFO_OVERFLOW,    // Bit 3: CAN RX FIFO0 overflowed
    ERR_FULLBUF_CANTX,         // Bit 4: Software TX queue was full
    ERR_FULLBUF_ETHRX,         // Bit 5: Ethernet RX buffer overflow

    ERR_MAX                    // Sentinel — total number of errors
} error_t;
```

## Error Register Bitmap

| Bit | Hex   | Name                     | Triggered By |
|-----|-------|--------------------------|-------------|
| 0   | 0x01  | `ERR_PERIPHINIT`         | `HAL_FDCAN_Start()` or `socket()` failure |
| 1   | 0x02  | `ERR_ETHTX_BUSY`        | `sendto()` returns error in `eth_transmit()` |
| 2   | 0x04  | `ERR_CAN_TXFAIL`        | `HAL_FDCAN_AddMessageToTxFifoQ()` failure |
| 3   | 0x08  | `ERR_CANRXFIFO_OVERFLOW` | RX FIFO0 full interrupt callback |
| 4   | 0x10  | `ERR_FULLBUF_CANTX`     | Software TX queue full in `can_tx()` |
| 5   | 0x20  | `ERR_FULLBUF_ETHRX`     | Ethernet RX buffer overflow |

## API

| Function | Description |
|----------|-------------|
| `error_assert(err)` | Sets the error bit and records the timestamp |
| `error_occurred(err)` | Returns 1 if the error has occurred, 0 otherwise |
| `error_timestamp(err)` | Returns the `HAL_GetTick()` value when the error was last asserted |
| `error_reg()` | Returns the full 32-bit error register |

## Implementation Details

```c
static uint32_t err_reg = 0;
static uint32_t err_time[ERR_MAX] = {0};

void error_assert(error_t err)
{
    if (err >= ERR_MAX) return;
    err_time[err] = HAL_GetTick();
    err_reg |= (1 << err);
}
```

- Errors are **sticky** — once set, a bit stays set until the device is reset
- The register is **not clearable** at runtime — a power cycle or reset is required
- Timestamps are overwritten on each assertion — only the last occurrence time is stored

## Reading the Error Register

The `E` SLCAN command returns the error register as an 8-digit hex string:

```
E 00000000\r     ← No errors
E 00000008\r     ← RX FIFO overflow occurred
E 0000001A\r     ← ETH TX busy + CAN RX FIFO overflow + CAN TX fail
```

---

[← Back to Home](Home)
