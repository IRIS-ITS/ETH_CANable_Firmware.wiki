# W5500 SPI HAL

**Files:** `w5500_stm32_hal.c` / `w5500_stm32_hal.h`

The SPI HAL is the glue layer between the STM32 HAL SPI driver and the WIZnet ioLibrary. It registers callback functions so the W5500 driver can perform SPI transactions without knowing the hardware details.

## Pin Definitions

```c
#define W5500_CS_GPIO_Port   SPI1_CS_GPIO_Port    // PA4
#define W5500_CS_Pin         SPI1_CS_Pin
#define W5500_RST_GPIO_Port  SPI1_RST_GPIO_Port   // PA3
#define W5500_RST_Pin        SPI1_RST_Pin
#define W5500_SPI_TIMEOUT_MS 100U
```

## Callback Functions

| Function | Purpose |
|----------|---------|
| `WIZCHIP_SPI_CS_Select()` | Drive CS low (start transaction) |
| `WIZCHIP_SPI_CS_Deselect()` | Drive CS high (end transaction) |
| `WIZCHIP_SPI_WriteByte(txData)` | SPI transmit single byte via `HAL_SPI_Transmit` |
| `WIZCHIP_SPI_ReadByte()` | SPI receive single byte via `HAL_SPI_TransmitReceive` (full-duplex, TX=0xFF) |
| `WIZCHIP_SPI_WriteBurst(pBuf, len)` | SPI burst transmit via `HAL_SPI_Transmit` |
| `WIZCHIP_SPI_ReadBurst(pBuf, len)` | SPI burst receive (byte-by-byte via `ReadByte`) |
| `WIZCHIP_Critical_Enter()` | Empty — SysTick kept running for HAL timeout support |
| `WIZCHIP_Critical_Exit()` | Empty |

## Hardware Reset — `WIZCHIP_Reset()`

```c
void WIZCHIP_Reset(void) {
    HAL_GPIO_WritePin(W5500_RST_GPIO_Port, W5500_RST_Pin, GPIO_PIN_RESET);
    WIZCHIP_Delay_ms(2);
    HAL_GPIO_WritePin(W5500_RST_GPIO_Port, W5500_RST_Pin, GPIO_PIN_SET);
    WIZCHIP_Delay_ms(200);
}
```

Asserts RST low for 2 ms, then waits 200 ms for the W5500 to complete its internal initialization.

## Delay Implementation — `WIZCHIP_Delay_ms(ms)`

Uses the ARM DWT (Data Watchpoint and Trace) cycle counter for precise microsecond-level delays:

1. Enables DWT cycle counter if not already running
2. Calculates `cycles_per_ms = SystemCoreClock / 1000`
3. Busy-waits using the DWT CYCCNT register
4. Falls back to NOP loop if DWT is unavailable

## Master Init — `WIZCHIP_Init()`

1. Sets CS high, RST high (idle state)
2. Registers all SPI callback functions with the WIZnet library
3. Performs hardware reset

---

[← Back to Home](Home)
