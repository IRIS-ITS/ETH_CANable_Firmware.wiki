# Building and Flashing

## Prerequisites

- **STM32CubeIDE** v1.19.0 or later
- **ST-Link** debugger connected via SWD
- USB cable for ST-Link

## Importing the Project

1. Open STM32CubeIDE
2. `File` → `Import` → `General` → `Existing Projects into Workspace`
3. Browse to the `ETH_CANable` directory
4. Check the project and click `Finish`

## Building

1. Select the project in the Project Explorer
2. `Project` → `Build Project` (or `Ctrl+B`)

### Typical Build Output

```
   text    data     bss     dec     hex filename
  26500     108    4724   31332    7a64 ETH_CANable.elf
```

| Section | Size | Contents |
|---------|------|----------|
| `.text` | ~26 KB | Code + constants (read-only) |
| `.data` | ~108 B | Initialized global variables |
| `.bss` | ~4.7 KB | Zero-initialized globals (TX queues, buffers) |

Total flash usage: ~26.6 KB out of 128 KB (20.8%).

## Flashing

1. Connect ST-Link to the SWD pins on the board
2. `Run` → `Debug` (or `F11`)
3. STM32CubeIDE will flash the binary and halt at `main()`
4. Press `F8` (Resume) to start the firmware

Alternatively, use `Run` → `Run` to flash and run without debugging.

## Debug Launch Configuration

The project includes `ETH_CANable Debug.launch` pre-configured for:
- ST-Link GDB server
- SWD interface
- Auto-reset and halt

## CubeMX Configuration

The `ETH_CANable.ioc` file contains the STM32CubeMX configuration. To modify peripheral settings:

1. Double-click `ETH_CANable.ioc` in the Project Explorer
2. Modify settings in the CubeMX GUI
3. Click `Generate Code` (gear icon)
4. User code in `/* USER CODE BEGIN */` blocks is preserved

### Key CubeMX Settings

| Peripheral | Configuration |
|------------|--------------|
| FDCAN1 | Classic CAN, 1 Mbit/s default, TX FIFO mode |
| FDCAN2 | Same as FDCAN1 |
| SPI1 | Full-duplex master, software NSS |
| GPIO | PA1/PA2 = LEDs, PA3 = W5500 RST, PA4 = SPI CS |
| RCC | HSE = 8 MHz, PLL → 170 MHz |

## Project Structure

```
ETH_CANable/
├── Core/
│   ├── Inc/           # Header files
│   │   ├── can.h
│   │   ├── slcan.h
│   │   ├── eth.h
│   │   ├── led.h
│   │   ├── error.h
│   │   └── w5500_stm32_hal.h
│   ├── Src/           # Source files
│   │   ├── main.c
│   │   ├── can.c
│   │   ├── slcan.c
│   │   ├── eth.c
│   │   ├── led.c
│   │   ├── error.c
│   │   ├── w5500_stm32_hal.c
│   │   ├── fdcan.c     (CubeMX generated)
│   │   ├── spi.c       (CubeMX generated)
│   │   └── gpio.c      (CubeMX generated)
│   └── Startup/       # Startup assembly
├── Drivers/           # STM32 HAL + CMSIS
├── test_eth_canable.py
├── test_loopback.py
├── test_hitam_loopback.py
└── ETH_CANable.ioc    # CubeMX project
```

---

[← Back to Home](Home)
