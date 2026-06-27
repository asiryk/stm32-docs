# Nucleo-L432KC — board overview

**MCU:** STM32L432KC — Cortex-M4F @ up to 80 MHz, 256 KB flash, 64 KB SRAM (48 KB SRAM1 + 16 KB SRAM2), FPU (single precision), MPU.
**Board:** STM32 Nucleo-32 (MB1180 ref board), UM1956. Onboard ST-LINK/V2-1 (USB Micro-B), Arduino Nano headers.
Sources: `_src/datasheet.txt` (DS11451), `_src/rm0394-reference.txt` (RM0394), `_src/um1956-nucleo32.txt`, `_src/stm32l432xx.h` (CMSIS).

## What's on the board
| Function | Pin | Notes |
|----------|-----|-------|
| User LED **LD3** (green) | **PB3** | active high. The "hello world" blink target. |
| ST-LINK Virtual COM (VCP) | **PA2 = USART2_TX**, **PA15 = USART2_RX** | default via SB2/SB3 ON. printf-debug over USB. |
| SWD debug | PA13 (SWDIO), PA14 (SWCLK) | ST-LINK on-board, no external probe needed. |
| Arduino D1/D0 | PA9 / PA10 = USART1_TX/RX | header UART if you want a second port. |
| Boot | BOOT0 via... | L432 boots from flash by default; system bootloader via nBOOT0 option bit / BOOT0 pin. |
| 32 kHz LSE crystal | PC14/PC15 | for RTC (check board fit). |
| No HSE crystal | — | board has **no external HSE**; clock from MSI/HSI16 + PLL. |

## Power / programming
- Powered over USB (ST-LINK). Default current limit: SB1 OFF = 300 mA max.
- Program/debug via on-board ST-LINK over SWD. Use OpenOCD `target/stm32l4x.cfg` + `interface/stlink.cfg`. See `../toolchain.md`.
- No external oscillator → max clock comes from internal HSI16 (16 MHz) feeding the PLL up to 80 MHz, or MSI.

## First-thing-to-know constants
- Flash origin `0x08000000`, length 256 KB. SRAM1 origin `0x20000000` (48 KB); SRAM2 `0x10000000`/`0x2000C000` alias (16 KB).
- Reset clock: **MSI @ 4 MHz, flash 0 wait states**, all peripherals off (must enable in RCC).
- Vector table at `0x08000000` (start of flash) after reset.

See `01-memory-map.md` for full address map, `02-rcc-clocks.md` to get to 80 MHz.
