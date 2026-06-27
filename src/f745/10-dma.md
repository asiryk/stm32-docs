# STM32F745 — DMA (stream model)

DMA1 = `0x4002_6000`, DMA2 = `0x4002_6400` (AHB1). **F7 uses the stream+channel model** (8 streams per controller, each can map one of 8 request channels) — different from the L4 channel/CSELR model. Ref RM0385 §8.

## Per-stream registers (`DMA1_Stream0` … `DMA2_Stream7`)
| Reg | Purpose |
|-----|---------|
| CR | EN(0), DMEIE/TEIE/HTIE/TCIE, DIR[7:6] (00 P→M, 01 M→P), CIRC(8), PINC(9), MINC(10), PSIZE[12:11], MSIZE[14:13], PL[17:16] prio, **CHSEL[27:25]** request channel, DBM double-buffer |
| NDTR | item count |
| PAR | peripheral address |
| M0AR / M1AR | memory address(es) |
| FCR | FIFO control (DMDIS, FTH) |
Status/clear: `DMA1->LISR/HISR` (read), `DMA1->LIFCR/HIFCR` (clear) — flags grouped 0–3 / 4–7.

## The board's pre-resolved stream/channel map (use these — conflict-free)
From hwdef:
| Use | Stream | Ch |
|-----|--------|----|
| ADC1 | DMA2 Stream4 | 0 |
| M1 PB0 (TIM3_CH3) | DMA1 Stream7 | 5 |
| M2 PB1 (TIM3_CH4) | DMA1 Stream2 | 5 |
| M3 PE9 (TIM1_CH1) | DMA2 Stream3 | 6 |
| M4 PE11 (TIM1_CH2) | DMA2 Stream2 | 6 |
| LED strip PD12 (TIM4_CH1) | DMA1 Stream0 | 2 |
For UART/SPI request→stream/channel options not listed here, grep RM0385 "DMA request mapping" tables — but note this board's BF/hwdef already chose non-conflicting ones for the FC roles.

## Setup pattern (memory→peripheral, e.g. DShot to TIM1_CH1)
```c
RCC->AHB1ENR |= RCC_AHB1ENR_DMA2EN;
DMA2_Stream3->PAR  = (uint32_t)&TIM1->CCR1;
DMA2_Stream3->M0AR = (uint32_t)dshot_buf;       // in SRAM1, 32-byte aligned
DMA2_Stream3->NDTR = DSHOT_LEN;
DMA2_Stream3->CR = (6u<<DMA_SxCR_CHSEL_Pos)
   | (1u<<DMA_SxCR_DIR_Pos)                      // mem->periph
   | DMA_SxCR_MINC
   | (2u<<DMA_SxCR_PSIZE_Pos) | (2u<<DMA_SxCR_MSIZE_Pos) // 32-bit
   | DMA_SxCR_TCIE;
SCB_CleanDCache_by_Addr((uint32_t*)dshot_buf, sizeof(dshot_buf)); // M7!
TIM1->DIER |= TIM_DIER_CC1DE;                    // CC1 DMA request
DMA2_Stream3->CR |= DMA_SxCR_EN;
```

## Two M7 rules that bite (repeat from `01-memory-map.md`)
1. DMA buffers must be in **SRAM1/SRAM2**, never DTCM/ITCM.
2. With D-cache on: **clean** before mem→periph, **invalidate** after periph→mem; 32-byte align + pad. Or put DMA buffers in an MPU non-cacheable region.
