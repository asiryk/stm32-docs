# STM32F745 — NVIC, SysTick, EXTI, caches (Cortex-M7)

Core peripherals at PPB `0xE000_0000`, CMSIS `core_cm7.h`. Same NVIC/SysTick/EXTI API as the M4 — see `../l432kc/04-nvic-systick.md`. M7-specific notes below.

## IRQ numbers (from `_src/stm32f745xx.h` IRQn_Type enum)
Examples relevant to this board:
```
EXTI1_IRQn = 7        (gyro int on PE1 -> EXTI line 1)
ADC_IRQn   = 18
TIM1_CC_IRQn = 27     (motor PWM/DShot compare)
USART1_IRQn = 37
DMA2_Stream4_IRQn = 60 (ADC DMA)
SPI4_IRQn  = 84       (gyro)
```
Grep the enum for any other: `grep "_IRQn" _src/stm32f745xx.h`.

## SysTick at 216 MHz
1 ms = 216000 ticks.
```c
SysTick->LOAD = 216000u - 1u;
SysTick->VAL  = 0;
SysTick->CTRL = SysTick_CTRL_CLKSOURCE_Msk | SysTick_CTRL_TICKINT_Msk | SysTick_CTRL_ENABLE_Msk;
```
For µs timing on an FC, prefer a free-running 32-bit timer (TIM2/TIM5) at 1 MHz, or `DWT->CYCCNT` (216 ticks/µs).

## L1 caches (the M7 thing the M4 doesn't have)
- Enable after clock setup: `SCB_EnableICache();  SCB_EnableDCache();`
- **DMA coherency is on you** when D-cache is enabled:
  - TX (CPU wrote, DMA reads): `SCB_CleanDCache_by_Addr((uint32_t*)buf, len);` before starting DMA.
  - RX (DMA wrote, CPU reads): `SCB_InvalidateDCache_by_Addr((uint32_t*)buf, len);` after DMA completes.
  - Keep DMA buffers 32-byte aligned and length a multiple of 32 (cache line) to avoid clobbering neighbors.
  - Alternative: carve a non-cacheable MPU region for all DMA buffers (simplest for an FC — set it once).
- Buffers must be in SRAM1/SRAM2, never DTCM/ITCM (DMA can't reach TCM). See `01-memory-map.md`.

## EXTI for gyro data-ready (PE1)
1. `RCC->APB2ENR |= RCC_APB2ENR_SYSCFGEN;`
2. `SYSCFG->EXTICR[0]` line1 field (bits[7:4]) = port E (=4).
3. `EXTI->IMR |= (1<<1); EXTI->RTSR |= (1<<1);` (rising edge data-ready).
4. `NVIC_EnableIRQ(EXTI1_IRQn);` In `EXTI1_IRQHandler`: `EXTI->PR = (1<<1);` to clear, then read gyro over SPI4.

## FPU
M7 has double-precision FPU. Build `-mcpu=cortex-m7 -mfpu=fpv5-d16 -mfloat-abi=hard`. Startup enables CP10/CP11.
