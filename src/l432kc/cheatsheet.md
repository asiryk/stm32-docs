# STM32L432KC — one-page cheatsheet

**Core:** Cortex-M4F @ ≤80 MHz · 256 KB flash @ `0x08000000` · 64 KB SRAM @ `0x20000000`. No HSE on Nucleo.
**Reset clock:** MSI 4 MHz, flash 0 WS, peripheral clocks OFF.
**Board:** LED LD3=PB3 · VCP=USART2 PA2(TX)/PA15(RX) · SWD PA13/PA14.

## Bases
```
RCC   0x40021000   GPIOA 0x48000000 (+0x400/port)   DMA1 0x40020000
FLASH 0x40022000   ADC1  0x50040000                 DMA2 0x40020400
PWR   0x40007000   USART2 0x40004400  USART1 0x40013800
SPI1  0x40013000   I2C1  0x40005400   TIM2 0x40000000  TIM1 0x40012C00
```

## Clock-enable bus map
- AHB2: GPIOx, ADC  → `RCC->AHB2ENR`
- AHB1: DMA1/2      → `RCC->AHB1ENR`
- APB1: USART2, I2C1, TIM2, PWR → `RCC->APB1ENR1`
- APB2: USART1, SPI1, TIM1, SYSCFG → `RCC->APB2ENR`

## 80 MHz recipe (HSI16)
`FLASH->ACR=4WS+caches` → HSION → `PLLCFGR: src=HSI16,M=1,N=10,R=2,PLLREN` → PLLON → `CFGR SW=PLL`. (see `02-rcc-clocks.md`)

## Per-pin checklist (AF peripheral)
1. `RCC->AHB2ENR` GPIO clock 2. `MODER`=AF(10) 3. `AFR[]`=AF# (datasheet table) 4. OTYPER/OSPEEDR/PUPDR 5. enable peripheral clock 6. configure peripheral.

## Common AF numbers (verify in datasheet)
USART1/2 = AF7 (PA15 RX = AF3) · SPI1 = AF5 · I2C1 = AF4 · TIM1/TIM2 = AF1.

## Grep recipes
```
grep "define SPI1_BASE" _src/stm32l432xx.h
grep -A40 "} TIM_TypeDef"  _src/stm32l432xx.h
grep -niE "PA9|PA10" _src/datasheet.txt | grep -i USART   # AF lookup
```
