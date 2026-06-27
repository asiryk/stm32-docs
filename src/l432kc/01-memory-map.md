# STM32L432KC — memory & peripheral map

All base addresses verified against `_src/stm32l432xx.h` (CMSIS, authoritative) and RM0394 §2.2.2.

## System memory
| Region | Base | Size |
|--------|------|------|
| Flash (code) | `0x0800_0000` | 256 KB |
| System memory (bootloader ROM) | `0x1FFF_0000` | 28 KB |
| Option bytes | `0x1FFF_7800` | — |
| SRAM1 | `0x2000_0000` | 48 KB |
| SRAM2 | `0x1000_0000` (also aliased `0x2000_C000`) | 16 KB |
| Peripherals | `0x4000_0000` | — |
| Cortex-M4 internal (SCB/NVIC/SysTick) | `0xE000_0000` | PPB |

## Peripheral bus bases (from CMSIS header)
```
PERIPH_BASE      = 0x40000000
APB1PERIPH_BASE  = 0x40000000
APB2PERIPH_BASE  = 0x40010000
AHB1PERIPH_BASE  = 0x40020000
AHB2PERIPH_BASE  = 0x48000000   (GPIO lives here)
```

## Most-used peripheral base addresses
| Peripheral | Base | Bus |
|-----------|------|-----|
| TIM2 | `0x4000_0000` | APB1 |
| TIM6 / TIM7 | `0x4000_1000` / `0x4000_1400` | APB1 |
| USART2 | `0x4000_4400` | APB1 |
| I2C1 | `0x4000_5400` | APB1 |
| PWR | `0x4000_7000` | APB1 |
| SYSCFG | `0x4001_0000` | APB2 |
| USART1 | `0x4001_3800` | APB2 |
| SPI1 | `0x4001_3000` | APB2 |
| TIM1 | `0x4001_2C00` | APB2 |
| TIM15/16 | `0x4001_4000` / `0x4001_4400` | APB2 |
| DMA1 / DMA2 | `0x4002_0000` / `0x4002_0400` | AHB1 |
| RCC | `0x4002_1000` | AHB1 |
| FLASH (registers) | `0x4002_2000` | AHB1 |
| GPIOA…GPIOH | `0x4800_0000` + `0x400`×port | AHB2 |
| ADC1 | `0x5004_0000` | AHB2 |

GPIO port stride = `0x400`: GPIOA `0x4800_0000`, GPIOB `0x4800_0400`, GPIOC `0x4800_0800`, GPIOH `0x4800_1C00`.

## To find anything else
Grep the CMSIS header for the exact base/offset/bitmask:
```
grep "define SPI1_BASE" _src/stm32l432xx.h
grep -A40 "} USART_TypeDef" _src/stm32l432xx.h     # register struct + offsets
grep "USART_CR1_UE" _src/stm32l432xx.h             # bit position macros
```
The header is the ground truth for register layout; RM0394 dump (`_src/rm0394-reference.txt`) for prose/procedures and bit-field meanings.
