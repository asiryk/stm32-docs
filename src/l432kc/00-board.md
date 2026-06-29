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

## Silkscreen names → MCU pins → registers
The labels printed on the board (`LD3`, `D0`–`D13`, `A0`–`A7`) are **board-level
aliases**, not MCU names. Each one resolves to an STM32 pin `Px y` (port `x`, bit `y`),
and *that* is what maps to registers: a pin `Px y` lives in GPIO port **`x`**, controlled
by **bit `y`** of that port's registers (`MODER` uses bits `[2y+1:2y]`, `ODR`/`IDR`/`BSRR`
use bit `y`). So driving any labelled pad is always: enable the port clock in `RCC`, then
touch bit `y` of `GPIOx`.

### GPIO port base addresses (AHB2, `AHB2PERIPH_BASE = 0x48000000`)
| Port | Base address | RCC enable bit |
|------|--------------|----------------|
| GPIOA | `0x4800_0000` | `RCC_AHB2ENR.GPIOAEN` (bit 0) |
| GPIOB | `0x4800_0400` | `RCC_AHB2ENR.GPIOBEN` (bit 1) |
| GPIOC | `0x4800_0800` | `RCC_AHB2ENR.GPIOCEN` (bit 2) |
| GPIOH | `0x4800_1C00` | `RCC_AHB2ENR.GPIOHEN` (bit 7) |

Register layout within a port (offsets from base): `MODER 0x00`, `OTYPER 0x04`,
`OSPEEDR 0x08`, `PUPDR 0x0C`, `IDR 0x10`, `ODR 0x14`, `BSRR 0x18`, `AFRL 0x20`, `AFRH 0x24`.
See `03-gpio.md` for bit-field details.

**Worked example — `LD3` (= `D13` = `PB3`):** port B → base `0x4800_0400`, bit 3.
Output mode: `GPIOB->MODER &= ~(0b11<<6); GPIOB->MODER |= (0b01<<6);`. Set high:
`GPIOB->BSRR = (1<<3);` Set low: `GPIOB->BSRR = (1<<19);` (reset bits are `y+16`).

### LEDs
| Label | Color | STM32 pin | Driven by | User-controllable? |
|-------|-------|-----------|-----------|--------------------|
| **LD1** (COM) | tricolor | — | ST-LINK MCU | **No** — USB comm status, not wired to the STM32L432. |
| **LD2** (PWR) | red | — | power rail | **No** — lights when +5 V present. |
| **LD3** (user) | green | **PB3** | STM32 GPIO | **Yes** — `GPIOB` bit 3, active high (via SB15). The blink target. |

Only **LD3** touches an MCU register. `LD3` is the same net as Arduino `D13` (SB15 ON).

### Arduino Nano headers (CN3 left, CN4 right)
`Dn`/`An` are silkscreen labels; the register column is the GPIO port+bit you actually write.
`A`-pins double as `ADC1` channels (analog) when configured as analog inputs.

| Label | STM32 pin | GPIO reg (port, bit) | Alt function | Notes |
|-------|-----------|----------------------|--------------|-------|
| D0  | PA10 | GPIOA, 10 | USART1_RX | |
| D1  | PA9  | GPIOA, 9  | USART1_TX | |
| D2  | PA12 | GPIOA, 12 | — | |
| D3  | PB0  | GPIOB, 0  | TIM1_CH2N | PWM (inverted ch) |
| D4  | PB7  | GPIOB, 7  | I2C1_SDA (SB18) | shared with A4; see SB18 |
| D5  | PB6  | GPIOB, 6  | TIM16_CH1N / I2C1_SCL (SB16) | shared with A5; see SB16 |
| D6  | PB1  | GPIOB, 1  | TIM1_CH3N | PWM (inverted ch) |
| D7  | PC14 | GPIOC, 14 | — | shared with OSC32_IN (LSE) |
| D8  | PC15 | GPIOC, 15 | — | shared with OSC32_OUT (LSE) |
| D9  | PA8  | GPIOA, 8  | TIM1_CH1 | PWM |
| D10 | PA11 | GPIOA, 11 | SPI1_CS (GPIO) / TIM1_CH4 | CS is plain GPIO |
| D11 | PB5  | GPIOB, 5  | SPI1_MOSI | no PWM |
| D12 | PB4  | GPIOB, 4  | SPI1_MISO | |
| D13 | PB3  | GPIOB, 3  | SPI1_SCK | also drives **LD3** |
| A0  | PA0  | GPIOA, 0  | ADC1_IN5  | |
| A1  | PA1  | GPIOA, 1  | ADC1_IN6  | |
| A2  | PA3  | GPIOA, 3  | ADC1_IN8  | |
| A3  | PA4  | GPIOA, 4  | ADC1_IN9  | |
| A4  | PA5  | GPIOA, 5  | ADC1_IN10 / I2C1_SDA (SB18) | I2C vs D4, per SB18 |
| A5  | PA6  | GPIOA, 6  | ADC1_IN11 / I2C1_SCL (SB16) | I2C vs D5, per SB16 |
| A6  | PA7  | GPIOA, 7  | ADC1_IN12 | |
| A7  | PA2  | GPIOA, 2  | ADC1_IN7  | **exclusive with VCP_TX** (USART2_TX); can't use both |

Power/reference pads (`VIN`, `+5V`, `+3V3`, `GND`, `AREF`, `RESET`) are not GPIO — they go
to the power tree / `NRST`, not a register. ADC channel numbers are from the datasheet
pinout; see `09-adc.md`.

## Power / programming
- Powered over USB (ST-LINK). Default current limit: SB1 OFF = 300 mA max.
- Program/debug via on-board ST-LINK over SWD. Use OpenOCD `target/stm32l4x.cfg` + `interface/stlink.cfg`. See `../toolchain.md`.
- No external oscillator → max clock comes from internal HSI16 (16 MHz) feeding the PLL up to 80 MHz, or MSI.

## First-thing-to-know constants
- Flash origin `0x08000000`, length 256 KB. SRAM1 origin `0x20000000` (48 KB); SRAM2 `0x10000000`/`0x2000C000` alias (16 KB).
- Reset clock: **MSI @ 4 MHz, flash 0 wait states**, all peripherals off (must enable in RCC).
- Vector table at `0x08000000` (start of flash) after reset.

See `01-memory-map.md` for full address map, `02-rcc-clocks.md` to get to 80 MHz.
