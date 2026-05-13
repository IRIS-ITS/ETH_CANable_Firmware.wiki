# LED Driver

**Files:** `led.c` / `led.h`

The LED driver provides non-blocking TX/RX activity indication using two GPIO-driven LEDs.

## Hardware Mapping

```c
#define LED_RX_Pin   LED1_Pin      // PA2
#define LED_RX_Port  LED1_GPIO_Port
#define LED_TX_Pin   LED2_Pin      // PA1
#define LED_TX_Port  LED2_GPIO_Port
#define LED_DURATION 25            // ms — on-time per blink
```

Both LEDs are active-high.

## API

| Function | Description |
|----------|-------------|
| `led_init()` | Set both LEDs off |
| `led_blink(n)` | Blocking blink — RX LED flashes `n` times (100 ms on, 100 ms off). Used at startup. |
| `led_rx_on()` | Request RX LED to turn on (non-blocking, rate-limited) |
| `led_tx_on()` | Request TX LED to turn on (non-blocking, rate-limited) |
| `led_process()` | Called from main loop — turns LEDs off after `LED_DURATION` ms |

## Non-Blocking Blink Mechanism

Each LED has two timestamps:
- `led_xx_laston` — tick when the LED was last turned on (0 = currently off)
- `led_xx_lastoff` — tick when the LED was last turned off

### Turn-On Logic (`led_rx_on` / `led_tx_on`)

```c
void led_rx_on(void)
{
    if (led_rx_laston == 0 && HAL_GetTick() - led_rx_lastoff > LED_DURATION)
    {
        HAL_GPIO_WritePin(LED_RX, GPIO_PIN_SET);
        led_rx_laston = HAL_GetTick();
    }
}
```

The LED only turns on if:
1. It's currently off (`laston == 0`)
2. Enough time has passed since it was last off (minimum gap of `LED_DURATION` ms)

This prevents the LED from appearing constantly on during high-traffic bursts — it creates a visible blinking effect.

### Turn-Off Logic (`led_process`)

```c
if (led_rx_laston > 0 && HAL_GetTick() - led_rx_laston > LED_DURATION)
{
    HAL_GPIO_WritePin(LED_RX, GPIO_PIN_RESET);
    led_rx_laston = 0;
    led_rx_lastoff = HAL_GetTick();
}
```

After `LED_DURATION` ms (25 ms), the LED is turned off and `lastoff` is recorded.

## Usage in the Firmware

| Trigger | LED |
|---------|-----|
| CAN frame received from bus | RX (green) |
| CAN frame queued for TX | TX (red) |
| Bitrate set | TX |
| Mode changed | TX |
| Channel opened | TX |

## Startup Blink

On boot, `led_blink(2)` flashes the RX LED twice (blocking) to indicate successful initialization.

---

[← Back to Home](Home)
