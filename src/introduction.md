# STM32 bare-metal docs — index

Working reference for writing **register-level C (no CubeIDE / no HAL)** for two targets. Optimized for fast lookup, not for reading cover-to-cover.

## Targets
| Dir | Chip | Core | Clock | Role |
|-----|------|------|-------|------|
| [`l432kc/`](l432kc/) | STM32L432KC (Nucleo-L432KC) | Cortex-M4F | ≤80 MHz | dev/learn board, on-board ST-Link. **Safe board to experiment on.** |
| [`f745/`](f745/) | STM32F745 (Flywoo GOKU GN745 AIO V3) | Cortex-M7 | 216 MHz | flight controller, 4-in-1 AM32 ESC, DJI O4. Real target. |

Start with [`toolchain.md`](toolchain.md) (build/flash, linker, startup, register idiom).

## How these docs are structured
Each target dir has numbered cheat-sheets (curated, code-first) + a `_src/` of raw greppable sources:
```
00-board  01-memory-map  02-rcc-clocks  03-gpio  04-nvic-systick
05-uart   06-spi  07-i2c  08-timers  09-adc  10-dma  cheatsheet.md
```
The two chips share most peripheral IP (USART/SPI/I2C/GPIO/TIM register models are nearly identical). The L432 docs explain mechanics in full; the F745 docs reference them and focus on F7 differences (caches, TCM/DMA, 216 MHz over-drive, board pinout).

## Source of truth (in each `_src/`)
| File | What | Use for |
|------|------|---------|
| `stm32*.h` (CMSIS device header) | **authoritative** register structs, `*_BASE`, bit macros, `IRQn` | exact addresses/bits/IRQs — grep this first |
| `system_stm32*.c` | ST clock-init template | reference only (F7 default HSE=25 MHz ≠ our 8 MHz) |
| `rm0394-reference.txt` (L432 only) | full RM0394 reference manual | peripheral procedures, bit-field meaning |
| `datasheet.txt` (L432) | DS11451 | **pin alternate-function tables**, electrical |
| `pm0214-cortexm4.txt` (L432) | Cortex-M4 prog manual | core/NVIC/SysTick/instructions |
| `um1956-nucleo32.txt`, `an2606`, `an3155` | Nucleo board, serial bootloader | board wiring, USART/DFU flashing |
| `hwdef-flywoo-f745.txt`, `betaflight-flywoof745aio.config` (F745) | **canonical board pinout** | which pin = which peripheral/DMA on the FC |

### F745 reference-manual note
ST's CDN blocks automated PDF download (bot management — every `st.com/resource/...` request times out). So **RM0385 / DS11532 / PM0253 were not vendored as PDFs.** Substitutes in use:
- Register/bit/IRQ truth → `f745/_src/stm32f745xx.h` (CMSIS, generated from ST's own data — as authoritative as the manual for addresses).
- Peripheral *procedures* → L432 RM0394 dump (same peripheral IP for USART/SPI/I2C/TIM/DMA/GPIO) + the curated F745 docs.
- If you want the prose PDFs, download manually in a browser: RM0385 (STM32F75x/F74x reference manual), STM32F745xx datasheet, PM0253 (Cortex-M7 prog manual), and drop them in `f745/_src/` — then `pdftotext -layout` them.

## Grep cookbook (run from a target dir)
```
grep "define USART1_BASE" _src/stm32f745xx.h          # base address
grep -A40 "} SPI_TypeDef"  _src/stm32f745xx.h          # register offsets in struct order
grep "SPI_CR1_BR" _src/stm32f745xx.h                   # bit position/mask
grep "_IRQn" _src/stm32f745xx.h                        # interrupt numbers
grep -niE "PA9|PA10" _src/datasheet.txt | grep USART   # (L432) pin AF lookup
```
