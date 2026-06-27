# Bare-metal toolchain (no CubeIDE, no HAL)

GCC + OpenOCD, register-level C. Same flow for both boards; only the `-mcpu`/`-mfpu`, linker memory, and OpenOCD target differ.

## Install (macOS)
```
brew install --cask gcc-arm-embedded     # arm-none-eabi-gcc
brew install openocd
```

## Register access idiom
Use ST's **CMSIS device headers** already vendored in `_src/`:
- L432: `l432kc/_src/stm32l432xx.h` (+ core_cm4.h from CMSIS-Core)
- F745: `f745/_src/stm32f745xx.h` (+ core_cm7.h)

These give `RCC`, `GPIOA`, `USART1`, every `*_BASE`, every bit macro (`USART_CR1_UE`), and the `IRQn_Type` enum — machine-generated, authoritative. Define the device macro and include the family header (`stm32l4xx.h` / `stm32f7xx.h`) or include the device header directly. You also need CMSIS-Core (`core_cm4.h`/`core_cm7.h`, `cmsis_gcc.h`) — fetch from `github.com/ARM-software/CMSIS_5` `CMSIS/Core/Include` if not present.

No HAL. No `stm32xx_hal_*.c`. Write to registers directly per the per-peripheral docs.

## Per-target build flags
| | L432KC | F745 |
|-|--------|------|
| cpu | `-mcpu=cortex-m4` | `-mcpu=cortex-m7` |
| fpu | `-mfpu=fpv4-sp-d16` | `-mfpu=fpv5-d16` |
| float-abi | `-mfloat-abi=hard` | `-mfloat-abi=hard` |
| define | `-DSTM32L432xx` | `-DSTM32F745xx` |

Common: `-mthumb -Wall -O2 -ffunction-sections -fdata-sections -Wl,--gc-sections -nostartfiles -T link.ld`.

## Startup (minimal)
You need: vector table (initial MSP, Reset_Handler, then handlers), a `Reset_Handler` that copies `.data` from flash to RAM, zeroes `.bss`, (M7: optionally enable FPU/caches), calls `main`. Either:
- write a tiny `startup.c` with a `__attribute__((section(".isr_vector")))` array of function pointers, or
- use ST's `startup_stm32l432xx.s` / `startup_stm32f745xx.s` (GCC variants in the CMSIS device repos under `Source/Templates/gcc/`).

The `SystemInit()` / `system_stm32*.c` templates are in `_src/` for reference (note: F7 template defaults `HSE_VALUE` to 25 MHz — **this board is 8 MHz**, set your own PLL per `f745/02-rcc-clocks.md`).

## Linker script memory (the only board-specific part)
```ld
/* L432KC */
MEMORY {
  FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 256K
  RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 64K   /* SRAM1+SRAM2 contiguous */
}
```
```ld
/* F745 */
MEMORY {
  FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K
  DTCM  (rwx) : ORIGIN = 0x20000000, LENGTH = 64K    /* stack/fast data, NOT DMA */
  RAM   (rwx) : ORIGIN = 0x20010000, LENGTH = 256K   /* SRAM1+SRAM2 - put DMA buffers here */
}
```
Place `.isr_vector` at flash start; `_estack` at top of RAM (F745: top of DTCM). On F745 keep DMA buffers in a section linked into `RAM` (SRAM1), never DTCM — see `f745/01-memory-map.md`.

## Flash + debug with OpenOCD
| | L432KC (Nucleo, on-board ST-Link) | F745 (Flywoo, external ST-Link on SWD pads) |
|-|-|-|
| cfg | `-f interface/stlink.cfg -f target/stm32l4x.cfg` | `-f interface/stlink.cfg -f target/stm32f7x.cfg` |

```
# flash
openocd -f interface/stlink.cfg -f target/stm32l4x.cfg \
  -c "program firmware.elf verify reset exit"
# debug (terminal 1 server, terminal 2 gdb)
openocd -f interface/stlink.cfg -f target/stm32f7x.cfg
arm-none-eabi-gdb firmware.elf -ex "target extended-remote :3333"
```
> **Flywoo F745 caution:** it boots Betaflight/AM32 from factory and the bootloader reserves the first flash sectors. Flashing your own firmware overwrites the FC firmware — make sure you can recover via DFU (BOOT pin / USB) before erasing. The L432KC Nucleo is the safe board to learn on.

## Convert / inspect
```
arm-none-eabi-objcopy -O binary firmware.elf firmware.bin
arm-none-eabi-size firmware.elf
arm-none-eabi-objdump -d firmware.elf | less
```

## Suggested project skeleton
```
project/
  link.ld
  startup.c            # vector table + Reset_Handler
  system.c             # clock setup (from f745/02 or l432kc/02)
  main.c
  cmsis/               # core_cmX.h, cmsis_gcc.h, device header (copy from _src or CMSIS_5)
  Makefile             # arm-none-eabi-gcc with flags above
```
