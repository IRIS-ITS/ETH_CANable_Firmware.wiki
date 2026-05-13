# Hardware Overview

## MCU: STM32G474CBT6 (LQFP48)

| Parameter           | Value                              |
|---------------------|-------------------------------------|
| Core                | ARM Cortex-M4F @ 170 MHz           |
| Flash               | 128 KB                              |
| SRAM                | 96 KB + 32 KB CCM                   |
| Package             | LQFP48                              |
| Clock source        | 8 MHz HSE crystal → PLL → 170 MHz  |
| CAN peripherals     | FDCAN1, FDCAN2 (classic CAN mode)   |
| Ethernet controller | W5500 via SPI1                      |

### Why STM32G474?

The STM32G474 was chosen because it provides **two independent FDCAN peripherals** (FDCAN1 and FDCAN2) in a single chip, enabling dual-channel CAN without external CAN controllers. The 170 MHz Cortex-M4F core provides ample headroom for real-time CAN frame processing and SPI communication with the W5500.

## Pin Mapping

| Function         | Pin(s)          | AF   | Notes                   |
|------------------|-----------------|------|-------------------------|
| FDCAN1 TX        | PA12            | AF9  | CAN channel 0 transmit  |
| FDCAN1 RX        | PA11            | AF9  | CAN channel 0 receive   |
| FDCAN2 TX        | PB13            | AF9  | CAN channel 1 transmit  |
| FDCAN2 RX        | PB12            | AF9  | CAN channel 1 receive   |
| SPI1 SCK         | PA5             | AF5  | W5500 SPI clock          |
| SPI1 MISO        | PA6             | AF5  | W5500 SPI data in        |
| SPI1 MOSI        | PA7             | AF5  | W5500 SPI data out       |
| SPI1 CS (NSS)    | PA4             | GPIO | W5500 chip select (SW)   |
| W5500 RST        | PA3             | GPIO | Active-low hardware reset|
| LED TX           | PA1             | GPIO | Active-high, TX activity |
| LED RX           | PA2             | GPIO | Active-high, RX activity |

## Clock Tree

```
8 MHz HSE Crystal
    │
    └─► PLL (M=2, N=85, P=2, Q=2, R=2)
            │
            └─► SYSCLK = 170 MHz
                    │
                    ├─► AHB  = 170 MHz (÷1)
                    ├─► APB1 = 170 MHz (÷1)  ← FDCAN clock, SPI1 clock
                    └─► APB2 = 170 MHz (÷1)
```

- **FDCAN clock** is derived from PCLK1 (170 MHz) with no additional divider (`FDCAN_CLOCK_DIV1`)
- **SPI1 clock** is derived from APB2 (170 MHz)

## CAN Transceiver

The MCU's FDCAN TX/RX pins connect to external CAN transceivers (e.g., SN65HVD230, MCP2551, or similar). Each CAN bus requires:

- A CAN transceiver IC
- 120Ω termination resistor (at each end of the bus)
- Proper ground connection between nodes

## W5500 Ethernet Controller

The W5500 is a hardwired TCP/IP embedded Ethernet controller connected via SPI1:

| W5500 Pin | STM32 Pin | Function             |
|-----------|-----------|----------------------|
| SCLK      | PA5       | SPI clock            |
| MISO      | PA6       | SPI data out (W5500→MCU) |
| MOSI      | PA7       | SPI data in (MCU→W5500)  |
| SCSn      | PA4       | Chip select (active low)  |
| RSTn      | PA3       | Hardware reset (active low)|

The W5500 handles the full TCP/IP stack in hardware, exposing a simple socket API. This firmware uses a single UDP socket.

## Power

The STM32G474 operates at 3.3V. The voltage regulator is configured for **Boost mode** (`PWR_REGULATOR_VOLTAGE_SCALE1_BOOST`) to support the full 170 MHz clock speed.

## Board Layout Reference

```
         ┌────────────────────────┐
         │      STM32G474         │
    CAN0 │ PA11(RX)  PA12(TX) ───┼──► CAN Transceiver 1 ──► Bus 0
         │                        │
    CAN1 │ PB12(RX)  PB13(TX) ───┼──► CAN Transceiver 2 ──► Bus 1
         │                        │
     SPI │ PA5/PA6/PA7/PA4/PA3 ──┼──► W5500 Module ──► RJ45
         │                        │
    LEDs │ PA1(TX)   PA2(RX)     │
         └────────────────────────┘
```

---

[← Back to Home](Home)
