# ETH_CANable Wiki

A **transparent dual-channel CAN ↔ Ethernet bridge** running on **STM32G474CBT6 + W5500**. It works exactly like a [CANable](https://github.com/normaldotcom/canable-fw) USB-to-CAN adapter, but replaces USB with **Ethernet (W5500 over SPI)** and extends from 1 CAN channel to **2 independent FDCAN channels**.

```
 ┌─────────────────────────────────────────────────────┐
 │                    STM32G474                        │
 │                                                     │
 │  ┌─────────┐    ┌─────────┐    ┌────────────────────┤
 │  │ FDCAN1  │◄──►│  SLCAN  │◄──►│       eth.c        │ 
 │  │ (ch 0)  │    │  Parser │    │    (W5500 UDP)     │ 
 │  ├─────────┤    │         │    │                    │ 
 │  │ FDCAN2  │◄──►│         │    │  IP: 192.168.3.100 │ 
 │  │ (ch 1)  │    │         │    │  Port: 5001        │ 
 │  └─────────┘    └─────────┘    └────────────────────┤
 │                                        │            │
 │  ┌─────────┐    ┌─────────┐           SPI1          │
 │  │  LEDs   │    │  Error  │            │            │
 │  │ PA1/PA2 │    │ Register│    ┌───────┴──────┐     │
 │  └─────────┘    └─────────┘    │    W5500     │     │
 │                                │  (Ethernet)  │     │
 └────────────────────────────────┴──────────────┴─────┘
```

## Wiki Structure

This wiki is split into two major sections:

### 🔧 STM32 Firmware & Hardware

Everything that runs on the microcontroller, from hardware pinouts to internal firmware modules.

| Page | Description |
|------|-------------|
| [Hardware Overview](Hardware-Overview) | MCU specs, pin mapping, schematic-level details |
| [CAN Driver](CAN-Driver) | Dual-channel FDCAN driver with TX FIFO queue |
| [SLCAN Parser](SLCAN-Parser) | ASCII protocol parser with channel prefix extension |
| [Ethernet Transport](Ethernet-Transport) | W5500 UDP socket initialization, RX polling, TX |
| [W5500 SPI HAL](W5500-SPI-HAL) | SPI glue layer between STM32 HAL and WIZnet ioLibrary |
| [LED Driver](LED-Driver) | Non-blocking TX/RX activity indicators |
| [Error Tracking](Error-Tracking) | Bitmap error register with timestamps |
| [Main Loop](Main-Loop) | Application entry point and super-loop architecture |
| [CAN Bit Timing](CAN-Bit-Timing) | FDCAN clock tree and prescaler calculations |
| [Building & Flashing](Building-and-Flashing) | STM32CubeIDE build and debug instructions |

### 💻 PC Communication & Host Tools

Everything that runs on the host PC — protocol details, Python test scripts, and usage examples.

| Page | Description |
|------|-------------|
| [SLCAN Protocol Reference](SLCAN-Protocol-Reference) | Complete command reference for the UDP-SLCAN protocol |
| [Network Configuration](Network-Configuration) | IP, MAC, port settings and how to change them |
| [Python Usage Guide](Python-Usage-Guide) | How to communicate with the device from Python |
| [Test Scripts](Test-Scripts) | Description of all included test scripts |
| [Hitam Integration](Hitam-Integration) | Application-level usage with the Hitam robot motor control system |

---

## Quick Start

1. **Flash** the firmware to the STM32G474 via ST-Link (see [Building & Flashing](Building-and-Flashing))
2. **Connect** Ethernet from PC to W5500 module
3. **Configure** PC network adapter to `192.168.3.x` subnet
4. **Send** SLCAN commands via UDP to `192.168.3.100:5001` (see [Python Usage Guide](Python-Usage-Guide))

## Based On

- [canable-fw](https://github.com/normaldotcom/canable-fw) — Original CANable SLCAN firmware for STM32F042
- [WIZnet ioLibrary](https://github.com/Wiznet/ioLibrary_Driver) — W5500 driver and socket API
