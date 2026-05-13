# Ethernet Transport

**Files:** `eth.c` / `eth.h`

The Ethernet transport layer manages the W5500 UDP socket, handles incoming datagram reception, dispatches SLCAN commands, and sends response datagrams back to the host PC.

## Configuration Defaults

Defined in `eth.h`:

```c
#define ETH_IP          {192, 168, 3, 100}
#define ETH_SUBNET      {255, 255, 255, 0}
#define ETH_GATEWAY     {192, 168, 3, 1}
#define ETH_MAC         {0x00, 0x08, 0xDC, 0x12, 0x34, 0x56}
#define ETH_UDP_PORT    5001
#define ETH_SOCK        0
#define ETH_RX_BUF_SIZE 256
```

## Initialization — `eth_init()`

1. Calls `WIZCHIP_Init()` — registers SPI callbacks, hardware reset
2. Configures socket buffers — 2 KB TX/RX per socket
3. Sets network info — IP, subnet, gateway, MAC (static)
4. Opens UDP socket on port 5001

## Client Tracking

Uses a **last-known-client** model. The first UDP datagram sets the client address. All responses go to this address. Only one host can communicate at a time.

## RX Processing — `eth_process()`

Called every main loop iteration. Receives UDP datagrams, splits on `\r`, and feeds each command to `slcan_parse_str()`. Multi-command datagrams are supported.

## TX — `eth_transmit(buf, len)`

Sends a UDP datagram to the last-known client. On failure, asserts `ERR_ETHTX_BUSY`.

---

[← Back to Home](Home)
