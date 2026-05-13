# Main Loop

**File:** `main.c`

The firmware runs a classic **bare-metal super-loop** architecture. There is no RTOS. All processing is cooperative and non-blocking.

## Boot Sequence

```c
HAL_Init();
SystemClock_Config();    // 8 MHz HSE → PLL → 170 MHz

MX_GPIO_Init();          // GPIO pins (LEDs, SPI CS/RST)
MX_FDCAN1_Init();        // FDCAN1 peripheral (ch0)
MX_FDCAN2_Init();        // FDCAN2 peripheral (ch1)
MX_SPI1_Init();          // SPI1 peripheral (W5500)

led_init();              // LEDs off
can_init(0);             // CAN ch0 defaults
can_init(1);             // CAN ch1 defaults
eth_init();              // W5500 reset + UDP socket open

led_blink(2);            // Visual boot confirmation
```

## Super-Loop

```c
while (1)
{
    eth_process();       // 1. Poll W5500 for incoming UDP → parse SLCAN commands
    led_process();       // 2. Update LED states (turn off after LED_DURATION)
    can_process(0);      // 3. Dequeue & transmit pending CAN frames on ch0
    can_process(1);      // 4. Dequeue & transmit pending CAN frames on ch1

    // 5. Poll both channels for received CAN frames
    for (uint8_t ch = 0; ch < NUM_CAN_CHANNELS; ch++)
    {
        while (is_can_msg_pending(ch, FDCAN_RX_FIFO0))
        {
            if (can_rx(ch, &rx_header, rx_data) == HAL_OK)
            {
                int16_t len = slcan_parse_frame(slcan_buf, &rx_header, rx_data, ch);
                if (len > 0)
                {
                    eth_transmit(slcan_buf, (uint16_t)len);
                    led_rx_on();
                }
            }
        }
    }
}
```

## Processing Order

| Step | Function | Purpose |
|------|----------|---------|
| 1 | `eth_process()` | Check W5500 for incoming UDP data, parse SLCAN commands |
| 2 | `led_process()` | Non-blocking LED timeout management |
| 3 | `can_process(0)` | Drain software TX queue → FDCAN1 hardware FIFO |
| 4 | `can_process(1)` | Drain software TX queue → FDCAN2 hardware FIFO |
| 5 | RX polling loop | Drain FDCAN RX FIFOs → serialize → `eth_transmit()` |

## Data Flow Summary

```
Host PC (UDP)                       CAN Bus
    │                                   │
    │  SLCAN cmd over UDP               │  CAN frame on bus
    ▼                                   ▼
eth_process()                    FDCAN RX FIFO
    │                                   │
    ▼                                   ▼
slcan_parse_str()              is_can_msg_pending()
    │                                   │
    ▼                                   ▼
can_tx() → txqueue            can_rx() → rx_header/data
                │                       │
                ▼                       ▼
          can_process()         slcan_parse_frame()
                │                       │
                ▼                       ▼
        FDCAN TX FIFO            eth_transmit()
                │                       │
                ▼                       ▼
           CAN Bus                Host PC (UDP)
```

## Error Handler

```c
void Error_Handler(void)
{
    __disable_irq();
    while (1) { }
}
```

HAL-level fatal errors (clock config failure, etc.) disable interrupts and halt forever.

## Clock Configuration

- HSE = 8 MHz → PLL (M=2, N=85, R=2) → SYSCLK = 170 MHz
- AHB, APB1, APB2 all run at 170 MHz (no dividers)
- Flash latency = 4 wait states (required at 170 MHz)
- Voltage scaling = Boost mode

---

[← Back to Home](Home)
