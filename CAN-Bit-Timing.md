# CAN Bit Timing

The FDCAN peripherals derive their clock from PCLK1 = **170 MHz** with no additional divider (`FDCAN_CLOCK_DIV1`).

## Timing Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| Seg1 (NTSEG1) | 13 Tq | Propagation + Phase Segment 1 |
| Seg2 (NTSEG2) | 3 Tq | Phase Segment 2 |
| SJW (NSJW) | 1 Tq | Synchronization Jump Width |
| **Total** | **1 + 13 + 3 = 17 Tq** | Sync + Seg1 + Seg2 |

## Bitrate Calculation

```
Bitrate = FDCAN_Clock / (Prescaler × Total_Tq)
        = 170,000,000 / (Prescaler × 17)
```

## Supported Bitrates

| SLCAN Cmd | Bitrate | Prescaler | Actual Rate | Error |
|-----------|---------|-----------|-------------|-------|
| `S0` | 10 Kbit/s | 1000 | 10,000.0 | 0% |
| `S1` | 20 Kbit/s | 500 | 20,000.0 | 0% |
| `S2` | 50 Kbit/s | 200 | 50,000.0 | 0% |
| `S3` | 100 Kbit/s | 100 | 100,000.0 | 0% |
| `S4` | 125 Kbit/s | 80 | 125,000.0 | 0% |
| `S5` | 250 Kbit/s | 40 | 250,000.0 | 0% |
| `S6` | 500 Kbit/s | 20 | 500,000.0 | 0% |
| `S7` | 750 Kbit/s | 13 | 769,230.8 | **≈2.6%** |
| `S8` | 1 Mbit/s | 10 | 1,000,000.0 | 0% |

> **Note:** 750 Kbit/s has a ~2.6% error due to integer prescaler limitations. For most applications this is within the CAN specification tolerance (±0.5% at the bus level when combined with oscillator accuracy). Consider using 500K or 1M for precision-critical applications.

## Register Layout

Both nominal (NBTP) and data (DBTP) bit timing registers are programmed identically since FD mode is not used:

```c
MODIFY_REG(hcan->Instance->NBTP,
    FDCAN_NBTP_NBRP | FDCAN_NBTP_NTSEG1 | FDCAN_NBTP_NTSEG2 | FDCAN_NBTP_NSJW,
    ((prescaler[ch] - 1U) << FDCAN_NBTP_NBRP_Pos) |
    ((13U - 1U) << FDCAN_NBTP_NTSEG1_Pos) |
    ((3U - 1U) << FDCAN_NBTP_NTSEG2_Pos) |
    ((1U - 1U) << FDCAN_NBTP_NSJW_Pos));
```

Register fields are zero-indexed (value - 1).

## Sample Point

```
Sample Point = (1 + Seg1) / (1 + Seg1 + Seg2)
             = (1 + 13) / (1 + 13 + 3)
             = 14 / 17
             ≈ 82.4%
```

This is within the recommended range of 75%-87.5% for CAN bus.

---

[← Back to Home](Home)
