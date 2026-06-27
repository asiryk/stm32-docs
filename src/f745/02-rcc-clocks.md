# STM32F745 — RCC / clocks → 216 MHz

RCC base `0x4002_3800`. Board HSE = **8 MHz** crystal. Ref: RM0385 §5 (not downloaded — values below verified vs `_src/stm32f745xx.h` macros + known F7 procedure).

## Reset state
SYSCLK = HSI 16 MHz, flash 0 WS, PLL off, peripheral clocks gated.

## Clock tree to 216 MHz (HSE 8 MHz)
PLL: f_VCO = HSE/**M** × **N**;  SYSCLK = f_VCO/**P**;  USB/SDMMC clk = f_VCO/**Q**.
- M=4 → 2 MHz PLL input (keep 1–2 MHz)
- N=216 → VCO = 432 MHz
- P=2 → **SYSCLK = 216 MHz**
- Q=9 → 48 MHz (USB FS) ✓

Bus limits: AHB ≤216, **APB1 ≤54**, **APB2 ≤108**. So HPRE=/1 (216), PPRE1=/4 (54), PPRE2=/2 (108).
> APB timer clocks are **doubled** when the APB prescaler ≠ /1: TIM on APB1 run at 108 MHz, TIM on APB2 at 216 MHz.

## Mandatory: over-drive + flash latency (you cannot reach 216 without over-drive)
**Order (speeding up):** set VOS scale1 → enable over-drive → set flash WS → start PLL → switch.
```c
RCC->APB1ENR |= RCC_APB1ENR_PWREN;
PWR->CR1 |= PWR_CR1_VOS;                 // VOS = 0b11 = scale 1 (max perf)
RCC->CR |= RCC_CR_HSEON;  while(!(RCC->CR & RCC_CR_HSERDY));
// over-drive
PWR->CR1 |= PWR_CR1_ODEN;   while(!(PWR->CSR1 & PWR_CSR1_ODRDY));
PWR->CR1 |= PWR_CR1_ODSWEN; while(!(PWR->CSR1 & PWR_CSR1_ODSWRDY));
// flash: 216 MHz @ 3.3V => 7 wait states, enable ART (prefetch+cache)
FLASH->ACR = FLASH_ACR_LATENCY_7WS | FLASH_ACR_PRFTEN | FLASH_ACR_ARTEN;
// PLL: src=HSE, M=4, N=216, P=/2 (PLLP field 00), Q=9
RCC->PLLCFGR = RCC_PLLCFGR_PLLSRC_HSE
             | (4u   << RCC_PLLCFGR_PLLM_Pos)
             | (216u << RCC_PLLCFGR_PLLN_Pos)
             | (0u   << RCC_PLLCFGR_PLLP_Pos)   // 00 => /2
             | (9u   << RCC_PLLCFGR_PLLQ_Pos);
RCC->CR |= RCC_CR_PLLON;  while(!(RCC->CR & RCC_CR_PLLRDY));
// prescalers then switch
RCC->CFGR = (RCC->CFGR & ~(RCC_CFGR_HPRE|RCC_CFGR_PPRE1|RCC_CFGR_PPRE2))
          | RCC_CFGR_HPRE_DIV1 | RCC_CFGR_PPRE1_DIV4 | RCC_CFGR_PPRE2_DIV2;
RCC->CFGR = (RCC->CFGR & ~RCC_CFGR_SW) | RCC_CFGR_SW_PLL;
while((RCC->CFGR & RCC_CFGR_SWS) != RCC_CFGR_SWS_PLL);
// SystemCoreClock = 216000000
```
> Cortex-M7 caches: enable after clocks with `SCB_EnableICache(); SCB_EnableDCache();` (core_cm7.h). Remember the DMA/cache coherency rules in `01-memory-map.md`.

## Peripheral clock enables (F7 bus layout)
| Peripheral | Enable |
|-----------|--------|
| GPIOA…K | `RCC->AHB1ENR |= RCC_AHB1ENR_GPIOxEN` |
| DMA1/2 | `RCC->AHB1ENR |= RCC_AHB1ENR_DMA1EN / DMA2EN` |
| TIM3 (motors M1/M2) | `RCC->APB1ENR |= RCC_APB1ENR_TIM3EN` |
| TIM1 (motors M3/M4) | `RCC->APB2ENR |= RCC_APB2ENR_TIM1EN` |
| SPI4 (gyro) | `RCC->APB2ENR |= RCC_APB2ENR_SPI4EN` |
| SPI1 (flash) | `RCC->APB2ENR |= RCC_APB2ENR_SPI1EN` |
| USART1 | `RCC->APB2ENR |= RCC_APB2ENR_USART1EN` |
| USART2/3, UART4/5 | `RCC->APB1ENR |= RCC_APB1ENR_USARTxEN` |
| USART6 | `RCC->APB2ENR |= RCC_APB2ENR_USART6EN` |
| I2C1 (baro) | `RCC->APB1ENR |= RCC_APB1ENR_I2C1EN` |
| ADC1 | `RCC->APB2ENR |= RCC_APB2ENR_ADC1EN` |
| PWR | `RCC->APB1ENR |= RCC_APB1ENR_PWREN` |
| SYSCFG | `RCC->APB2ENR |= RCC_APB2ENR_SYSCFGEN` |

> F7 has a single `APB1ENR`/`APB2ENR` (not the L4 split). Grep `_src/stm32f745xx.h` for exact `RCC_APB*ENR_*` names.
