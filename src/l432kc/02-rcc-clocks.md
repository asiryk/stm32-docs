# STM32L432KC — RCC / clocks

RCC base `0x4002_1000`. CMSIS: `RCC->...`. Ref: RM0394 §6. The board has **no HSE**, so use HSI16 (or MSI) as PLL source.

## Reset state
- SYSCLK = **MSI @ 4 MHz**, flash 0 WS, PLL off, most peripheral clocks **gated** (you must enable each).
- Every peripheral needs its bus clock enabled in `RCC->AHBxENR` / `RCC->APBxENR` before its registers respond.

## Clock sources
| Source | Freq | Notes |
|--------|------|-------|
| MSI | 100 kHz–48 MHz (default 4 MHz) | RC, can be PLL source, can autotrim to LSE |
| HSI16 | 16 MHz | RC, good PLL source on this board |
| LSE | 32.768 kHz | needs crystal, for RTC |
| LSI | ~32 kHz | RC, for IWDG/RTC |
| PLL | up to 80 MHz | (HSI16 or MSI) × N / (M, R) |

## Target: 80 MHz from HSI16 (recommended on Nucleo-L432KC)
PLL: f_VCO = f_in × (N/M); SYSCLK = f_VCO / R.
With HSI16 (16 MHz): M=1, N=10, R=2 → VCO=160 MHz → SYSCLK = 80 MHz.

**Sequence (order matters):**
1. Set flash latency **first** (going faster): `FLASH->ACR`: `LATENCY = 4 WS` (≤80 MHz), enable prefetch/ICEN/DCEN. Read back to confirm.
2. Enable HSI16: `RCC->CR |= RCC_CR_HSION`; wait `RCC_CR_HSIRDY`.
3. Configure PLL while **off**: `RCC->PLLCFGR`: `PLLSRC=HSI16(0b10)`, `PLLM=1` (field=0), `PLLN=10`, `PLLR=2` (field=00), set `PLLREN`.
4. `RCC->CR |= RCC_CR_PLLON`; wait `RCC_CR_PLLRDY`.
5. Set bus prescalers (keep APB1/APB2 ≤ 80 MHz): `RCC->CFGR`: `HPRE=/1`, `PPRE1=/1`, `PPRE2=/1`.
6. Switch: `RCC->CFGR |= RCC_CFGR_SW_PLL`; wait until `((RCC->CFGR & RCC_CFGR_SWS) == RCC_CFGR_SWS_PLL)`.

> If `VOS` (PWR->CR1) is Range 2, 80 MHz is not allowed — ensure **Range 1** (reset default) for 80 MHz.

```c
// HSI16 -> PLL -> 80 MHz
FLASH->ACR = FLASH_ACR_LATENCY_4WS | FLASH_ACR_PRFTEN | FLASH_ACR_ICEN | FLASH_ACR_DCEN;
RCC->CR |= RCC_CR_HSION;            while(!(RCC->CR & RCC_CR_HSIRDY));
RCC->PLLCFGR = (2<<RCC_PLLCFGR_PLLSRC_Pos)   // 0b10 = HSI16
             | (0<<RCC_PLLCFGR_PLLM_Pos)     // /1
             | (10<<RCC_PLLCFGR_PLLN_Pos)    // x10
             | (0<<RCC_PLLCFGR_PLLR_Pos)     // /2
             | RCC_PLLCFGR_PLLREN;
RCC->CR |= RCC_CR_PLLON;            while(!(RCC->CR & RCC_CR_PLLRDY));
RCC->CFGR = (RCC->CFGR & ~RCC_CFGR_SW) | RCC_CFGR_SW_PLL;
while((RCC->CFGR & RCC_CFGR_SWS) != RCC_CFGR_SWS_PLL);
// SystemCoreClock = 80000000
```

## Peripheral clock enables (the gotcha that wastes hours)
| Peripheral | Enable bit |
|-----------|-----------|
| GPIOA…H | `RCC->AHB2ENR |= RCC_AHB2ENR_GPIOxEN` |
| DMA1/2 | `RCC->AHB1ENR |= RCC_AHB1ENR_DMA1EN` |
| USART2 | `RCC->APB1ENR1 |= RCC_APB1ENR1_USART2EN` |
| USART1 | `RCC->APB2ENR |= RCC_APB2ENR_USART1EN` |
| SPI1 | `RCC->APB2ENR |= RCC_APB2ENR_SPI1EN` |
| I2C1 | `RCC->APB1ENR1 |= RCC_APB1ENR1_I2C1EN` |
| TIM2 | `RCC->APB1ENR1 |= RCC_APB1ENR1_TIM2EN` |
| TIM1 | `RCC->APB2ENR |= RCC_APB2ENR_TIM1EN` |
| ADC | `RCC->AHB2ENR |= RCC_AHB2ENR_ADCEN` |
| PWR | `RCC->APB1ENR1 |= RCC_APB1ENR1_PWREN` |

> Note L4 splits APB1 into `APB1ENR1`/`APB1ENR2`. Grep `_src/stm32l432xx.h` for the exact `RCC_APB1ENR1_*` name.

Peripheral clock **mux** for USART/I2C/ADC is in `RCC->CCIPR` (default = PCLK). ADC clock source via `RCC->CCIPR ADCSEL` (use SYSCLK or PLLSAI1).
