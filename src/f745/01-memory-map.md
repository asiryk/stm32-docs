# STM32F745 — memory & peripheral map

Cortex-M7. Bases verified against `_src/stm32f745xx.h` (CMSIS, authoritative).

## System memory (note the TCM + cache architecture)
| Region | Base | Size | Notes |
|--------|------|------|-------|
| ITCM flash (alias) | `0x0020_0000` | 1 MB | flash seen by CPU over ITCM bus (0-wait code) |
| Flash (AXI) | `0x0800_0000` | 1 MB | normal flash address (use this for vectors/linker) |
| ITCM RAM | `0x0000_0000` | 16 KB | tightly-coupled, fast, **not DMA-accessible** |
| DTCM RAM | `0x2000_0000` | 64 KB | tightly-coupled data, fast, **not reachable by DMA** |
| SRAM1 | `0x2001_0000` | 240 KB | main RAM, DMA-capable |
| SRAM2 | `0x2004_C000` | 16 KB | DMA-capable |
| System bootloader ROM | `0x0010_0000` | — | DFU/USART boot |
| Peripherals | `0x4000_0000` | — | |
| Cortex-M7 PPB (NVIC/SCB/cache ctrl) | `0xE000_0000` | — | |

> **DMA + TCM trap:** DMA controllers cannot access ITCM/DTCM. DMA buffers must live in SRAM1/SRAM2. Put the stack/fast data in DTCM, DMA buffers in SRAM1.
> **Cache + DMA trap:** D-cache is on → after CPU writes a TX buffer call `SCB_CleanDCache_by_Addr`; before reading an RX buffer DMA filled, call `SCB_InvalidateDCache_by_Addr`. Or mark the region non-cacheable via MPU.

## Bus bases
```
PERIPH_BASE      = 0x40000000
APB1PERIPH_BASE  = 0x40000000
APB2PERIPH_BASE  = 0x40010000
AHB1PERIPH_BASE  = 0x40020000   (GPIO, RCC, DMA, FLASH here)
AHB2PERIPH_BASE  = 0x50000000
```

## Most-used peripheral bases
| Peripheral | Base | Bus |
|-----------|------|-----|
| TIM3 | `0x4000_0400` | APB1 |
| TIM5 | `0x4000_0C00` | APB1 |
| USART2/3 | `0x4000_4400` / `0x4000_4800` | APB1 |
| UART4/5 | `0x4000_4C00` / `0x4000_5000` | APB1 |
| I2C1 | `0x4000_5400` | APB1 |
| PWR | `0x4000_7000` | APB1 |
| TIM1 | `0x4001_0000` | APB2 |
| USART1 | `0x4001_1000` | APB2 |
| USART6 | `0x4001_1400` | APB2 |
| ADC1 | `0x4001_2000` | APB2 |
| SPI1 | `0x4001_3000` | APB2 |
| SPI4 | `0x4001_3400` | APB2 (gyro!) |
| SYSCFG | `0x4001_3800` | APB2 |
| TIM8 | `0x4001_0400` | APB2 |
| GPIOA…K | `0x4002_0000` + `0x400`×port | AHB1 |
| RCC | `0x4002_3800` | AHB1 |
| FLASH (regs) | `0x4002_3C00` | AHB1 |
| DMA1 / DMA2 | `0x4002_6000` / `0x4002_6400` | AHB1 |

GPIO stride `0x400`: GPIOA `0x4002_0000`, GPIOB `0x4002_0400`, GPIOE `0x4002_1000`.

## Grep recipes
```
grep "define SPI4_BASE" _src/stm32f745xx.h
grep -A45 "} DMA_Stream_TypeDef" _src/stm32f745xx.h
grep "SPI4_IRQn\|DMA2_Stream4_IRQn" _src/stm32f745xx.h
```
