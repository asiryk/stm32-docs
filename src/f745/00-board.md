# Flywoo GOKU GN 745 45A AIO V3 — board resource map

**MCU:** STM32F745 — Cortex-**M7** @ 216 MHz, 1 MB flash, 320 KB RAM, FPU (double-precision), L1 I-cache + D-cache.
**Board:** Flywoo GOKU GN745 45A AIO 32bit V3 (AIO = FC + 45A 4-in-1 AM32 ESC). Set up for DJI O4 / O4 Pro (digital video over UART, MSP DisplayPort — the on-board MAX7456 analog OSD is unused with O4).
**HSE crystal: 8 MHz** (hwdef `OSCILLATOR_HZ 8000000`). Flash 1024 KB; bootloader/BF reserves first sectors.

> Pinout is the canonical Betaflight/ArduPilot resource map. Sources: `_src/betaflight-flywoof745aio.config`, `_src/hwdef-flywoo-f745.txt`. **Verify against the paper leaflet for solder-pad labels.**

## Sensors / peripherals on board
| Function | Bus / pins | Chip / detail |
|----------|-----------|---------------|
| **Gyro + Accel** | **SPI4** SCK=PE2, MISO=PE5, MOSI=PE6, **CS=PE4**, **EXTI(int)=PE1** | MPU6000 (early V3) **or ICM-42688-P** (later batches). Detect by WHO_AM_I. Align CW270. |
| **Barometer** | **I2C1** SCL=PB6, SDA=PB7 | BMP280 or DPS310 (probe both addrs) |
| **Mag/compass** (ext) | I2C1 (same bus) | optional |
| **Blackbox flash** | **SPI1** SCK=PA5, MISO=PA6, MOSI=PA7, **CS=PA4** | W25Q128 (16 MB) dataflash |
| **OSD (analog)** | **SPI2** SCK=PB13, MISO=PB14, MOSI=PB15, **CS=PB12** | MAX7456 — unused with DJI O4 |
| **DJI O4 air unit** | a UART (commonly UART1 or UART2) | MSP DisplayPort + telemetry, 5V/9V pad |

## Motors (4-in-1 ESC) — primary outputs
| Motor | Pin | Timer/ch | DMA |
|-------|-----|----------|-----|
| M1 | PB0 | TIM3_CH3 (AF2) | DMA1 Stream7 Ch5 |
| M2 | PB1 | TIM3_CH4 (AF2) | DMA1 Stream2 Ch5 |
| M3 | PE9 | TIM1_CH1 (AF1) | DMA2 Stream3 Ch6 |
| M4 | PE11 | TIM1_CH2 (AF1) | DMA2 Stream2 Ch6 |
(Extra motor pads M5–M8: PC9 TIM8_CH4, PA3 TIM5_CH4, PB4 TIM3_CH1, PB5 TIM3_CH2.)
Use these timer channels + DMA for **DShot** (or PWM). See `08-timers.md` + `10-dma.md`.

## UARTs (7 total)
| UART | TX | RX | DMA capability |
|------|----|----|----------------|
| USART1 | PA9 | PA10 | TX DMA |
| USART2 | PD5 | PD6 | TX DMA |
| USART3 | PB10 | PB11 | **RX+TX DMA** (full) |
| UART4 | PA0 | PA1 | TX DMA |
| UART5 | PC12 | PD2 | no DMA |
| USART6 | PC6 | PC7 | TX DMA |
| UART7 | PE8 | PE7 | no DMA |
PPM/RX input: PE13 (TIM1_CH3). 

## ADC (ADC1, DMA2 Stream4 Ch0)
| Signal | Pin | Channel |
|--------|-----|---------|
| VBAT | PC3 | ADC1_IN13 |
| Current | PC2 | ADC1_IN12 |
| RSSI | PC5 | ADC1_IN15 |
(BF `ibata_scale=175`. Verify channel numbers in `_src/datasheet-f745`… or CMSIS/AF table.)

## Misc
- Beeper PD15 (active, `beeper_inversion ON`), LED strip PD12 (TIM4_CH1, DMA1 Stream0 Ch2), LED PA2.
- PINIO1 PC0, USB detect PA8, USB DP/DM PA12/PA11.
- SWD pads PA13/PA14 → flash via external ST-Link + OpenOCD `target/stm32f7x.cfg` (no DFU by default). See `../toolchain.md`.

## Gyro note
If WHO_AM_I (reg 0x75 MPU / 0x75 ICM) ≠ MPU6000's 0x68, it's ICM-42688-P (WHO_AM_I 0x47, reg 0x75). The two need different init + SPI max clock (MPU6000: 1 MHz config / 20 MHz data; ICM42688: up to ~24 MHz). See `06-spi.md`.
