# CAN Driver

**Files:** `can.c` / `can.h`

The CAN driver manages both FDCAN peripherals (FDCAN1 = channel 0, FDCAN2 = channel 1) with per-channel state, a software TX FIFO queue, and direct register manipulation for runtime reconfiguration.

## Channel Architecture

Each channel has independent:
- **Bus state** — `OFF_BUS` or `ON_BUS`
- **Prescaler** — determines bitrate
- **Mode** — Normal, Bus Monitoring (silent), or Internal Loopback
- **Auto-retransmission** — enabled or disabled
- **TX queue** — 28-entry circular buffer

```c
#define NUM_CAN_CHANNELS  2
#define TXQUEUE_LEN       28
#define TXQUEUE_DATALEN   8
```

## State Machine

```
                    can_init()
                       │
                       ▼
   ┌──────────────  OFF_BUS  ◄──────────────┐
   │                   │                     │
   │  can_set_bitrate()│                     │ can_disable()
   │  can_set_silent() │                     │
   │  can_set_loopback()│                    │
   │  can_set_autoretransmit()               │
   │                   │                     │
   │              can_enable()               │
   │                   │                     │
   │                   ▼                     │
   │               ON_BUS  ──────────────────┘
   │                   │
   │            can_tx() / can_rx()
   │            can_process()
   │                   │
   └───────────────────┘
          (config only while OFF_BUS)
```

> **Important:** All configuration commands (`can_set_bitrate`, `can_set_silent`, `can_set_loopback`, `can_set_autoretransmit`) are only accepted while the channel is `OFF_BUS`. You must call `can_disable()` before reconfiguring, then `can_enable()` to apply.

## Initialization — `can_init(ch)`

Sets per-channel defaults:
- Prescaler = 10 (1 Mbit/s)
- Mode = `FDCAN_MODE_NORMAL`
- Auto-retransmission = `DISABLE`
- Bus state = `OFF_BUS`
- TX queue head/tail = 0

Maps handles: `can_handles[0] = &hfdcan1`, `can_handles[1] = &hfdcan2`.

## Enabling a Channel — `can_enable(ch)`

This is where the heavy lifting happens. The function:

1. **Enters INIT mode** — sets `CCCR.INIT` and waits for acknowledgment
2. **Unlocks configuration** — sets `CCCR.CCE` (Configuration Change Enable)
3. **Writes bit timing** — sets NBTP and DBTP registers with the stored prescaler and fixed timing segments (Seg1=13, Seg2=3, SJW=1)
4. **Configures CAN mode** via direct register manipulation:
   - **Normal**: clears MON, TEST, LBCK
   - **Bus Monitoring** (silent): sets MON
   - **Internal Loopback**: sets MON + TEST + LBCK
5. **Configures auto-retransmission** — sets or clears `CCCR.DAR`
6. **Locks configuration** — clears `CCCR.CCE`
7. **Sets up RX filter** — accepts all standard and extended IDs into RX FIFO0
8. **Starts the peripheral** — `HAL_FDCAN_Start()`
9. **Enables FIFO0 full interrupt** — for overflow detection

## Disabling a Channel — `can_disable(ch)`

Calls `HAL_FDCAN_Stop()` and sets bus state to `OFF_BUS`.

## TX Queue — `can_tx(ch, header, data)`

Frames are not sent immediately. Instead they are enqueued in a circular buffer:

```c
typedef struct cantxbuf_ {
    uint8_t data[TXQUEUE_LEN][TXQUEUE_DATALEN];   // 28 × 8 bytes
    FDCAN_TxHeaderTypeDef header[TXQUEUE_LEN];     // 28 headers
    uint8_t head;
    uint8_t tail;
} can_txbuf_t;
```

- **Queue full** → asserts `ERR_FULLBUF_CANTX` and returns `HAL_ERROR`
- **Queue not full** → copies header and data, advances head

## TX Processing — `can_process(ch)`

Called from the main loop. If:
1. The queue has pending frames (`tail != head`), AND
2. The hardware TX FIFO has free slots (`HAL_FDCAN_GetTxFifoFreeLevel > 0`)

Then it dequeues one frame and submits it via `HAL_FDCAN_AddMessageToTxFifoQ()`. On failure, asserts `ERR_CAN_TXFAIL`.

## RX — `can_rx(ch, header, data)`

Directly reads from RX FIFO0 via `HAL_FDCAN_GetRxMessage()`. Called from the main loop when `is_can_msg_pending()` returns true.

## FIFO Overflow Callback

```c
void HAL_FDCAN_RxFifo0FullCallback(FDCAN_HandleTypeDef *hfdcan)
{
    error_assert(ERR_CANRXFIFO_OVERFLOW);
}
```

The RX FIFO0 full interrupt fires when the hardware FIFO fills up faster than the main loop can drain it. This sets the `ERR_CANRXFIFO_OVERFLOW` bit in the error register.

## RX Filter Configuration

The filter is configured to accept **all frames** (no filtering):

```c
filter.FilterType = FDCAN_FILTER_MASK;
filter.FilterConfig = FDCAN_FILTER_TO_RXFIFO0;
filter.FilterID1 = 0x000;    // match value
filter.FilterID2 = 0x000;    // mask (all bits = don't care)
```

Global filter additionally accepts all non-matching standard and extended frames into RX FIFO0.

## DLC Conversion Helpers

```c
static inline uint8_t fdcan_dlc_to_len(uint32_t dlc);   // FDCAN DLC field → byte count (0-8)
static inline uint32_t len_to_fdcan_dlc(uint8_t len);    // byte count → FDCAN DLC field
```

These handle the STM32 HAL's DLC encoding where classic CAN values 0-8 map directly.

---

[← Back to Home](Home)
