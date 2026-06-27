# STM32F745 / Flywoo GOKU GN745 AIO V3 — one-page cheatsheet

**Core:** Cortex-M7 @ 216 MHz · 1 MB flash @ `0x08000000` · 320 KB RAM (DTCM 64K @0x20000000, SRAM1 240K @0x20010000) · I+D cache. HSE **8 MHz**.
**Reset clock:** HSI 16 MHz, flash 0 WS, clocks OFF.

## Bases
```
RCC 0x40023800  GPIOA 0x40020000(+0x400/port)  DMA1 0x40026000  DMA2 0x40026400
PWR 0x40007000  FLASH(reg) 0x40023C00          ADC1 0x40012000
SPI4 0x40013400(gyro)  SPI1 0x40013000(flash)  SPI2 0x40003800(osd)
USART1 0x40011000  USART3 0x40004800  I2C1 0x40005400  TIM1 0x40010000  TIM3 0x40000400
```

## Bus map for clock-enable
- AHB1: GPIOx, DMA1/2 → `RCC->AHB1ENR`
- APB1 (54 MHz): USART2/3, UART4/5/7, I2C1, TIM2-5, PWR → `RCC->APB1ENR`
- APB2 (108 MHz): USART1/6, SPI1/4, ADC1, TIM1/8, SYSCFG → `RCC->APB2ENR`
- TIM clocks doubled: APB1 TIM=108 MHz, APB2 TIM=216 MHz.

## 216 MHz recipe (HSE 8)
PWR VOS=scale1 → HSEON → ODEN/ODSWEN (wait ODRDY/ODSWRDY) → FLASH 7WS+ART → PLL(src=HSE,M=4,N=216,P=2,Q=9) → HPRE/1,PPRE1/4,PPRE2/2 → SW=PLL → enable I/D cache. (see `02-rcc-clocks.md`)

## Board pin quick-ref
```
GYRO  SPI4  SCK PE2 MISO PE5 MOSI PE6 CS PE4 INT PE1   (MPU6000 0x68 / ICM42688 0x47)
FLASH SPI1  SCK PA5 MISO PA6 MOSI PA7 CS PA4           (W25Q128)
OSD   SPI2  SCK PB13 MISO PB14 MOSI PB15 CS PB12       (MAX7456, unused w/ O4)
BARO  I2C1  SCL PB6 SDA PB7                            (BMP280/DPS310)
MOTORS M1 PB0 TIM3CH3 | M2 PB1 TIM3CH4 | M3 PE9 TIM1CH1 | M4 PE11 TIM1CH2
ADC   VBAT PC3(IN13) CURR PC2(IN12) RSSI PC5(IN15)  -> DMA2 S4 C0
UARTs 1:PA9/PA10 2:PD5/PD6 3:PB10/PB11(fullDMA) 4:PA0/PA1 5:PC12/PD2 6:PC6/PC7 7:PE8/PE7
LED strip PD12 TIM4CH1 | Beeper PD15 | SWD PA13/PA14
```

## M7 gotchas
- DMA buffers in SRAM1/2 only (not DTCM/ITCM).
- D-cache on: clean before TX-DMA, invalidate after RX-DMA; 32-byte align. Or MPU non-cacheable region.
- TIM1(APB2)=216 MHz vs TIM3(APB1)=108 MHz → different ARR for same DShot rate.

## Grep recipes
```
grep "define SPI4_BASE" _src/stm32f745xx.h
grep -A45 "} DMA_Stream_TypeDef" _src/stm32f745xx.h
grep "_IRQn" _src/stm32f745xx.h | grep -iE "spi4|tim1|dma2_stream4|exti1"
```
