# STM32F745 — ADC (battery / current / RSSI)

ADC1 = `0x4001_2000` (APB2). 12-bit. **F7 ADC = classic F4-style** (SR/CR1/CR2/SQR/SMPR/DR), simpler than the L4 ADC — no deep-power-down/voltage-regulator dance. Ref RM0385 §15.

## Board analog inputs
| Signal | Pin | ADC1 channel |
|--------|-----|--------------|
| VBAT | PC3 | IN13 |
| Current | PC2 | IN12 |
| RSSI | PC5 | IN15 |
DMA: ADC1 → **DMA2 Stream4 Channel0** (from hwdef). BF `ibata_scale=175`, `vbat` via resistor divider (scale per board, ~110).

## Minimal multi-channel + DMA (continuous, circular) — ideal for FC telemetry
```c
RCC->APB2ENR |= RCC_APB2ENR_ADC1EN;
RCC->AHB1ENR |= RCC_AHB1ENR_DMA2EN;
// PC2,PC3,PC5 = analog: GPIOC MODER = 11 for those pins
GPIOC->MODER |= (3u<<(2*2))|(3u<<(3*2))|(3u<<(5*2));

ADC1->SMPR1 = /* long sampling time for channels 12,13,15 */ 0x07u*(...);
ADC1->SQR1  = (3-1) << ADC_SQR1_L_Pos;          // 3 conversions
ADC1->SQR3  = (13<<0) | (12<<5) | (15<<10);      // SQ1=IN13,SQ2=IN12,SQ3=IN15
ADC1->CR1   = ADC_CR1_SCAN;
ADC1->CR2   = ADC_CR2_DMA | ADC_CR2_DDS | ADC_CR2_CONT | ADC_CR2_ADON;

// DMA2 Stream4 Ch0 -> &ADC1->DR -> uint16_t adc[3] (circular)
DMA2_Stream4->PAR  = (uint32_t)&ADC1->DR;
DMA2_Stream4->M0AR = (uint32_t)adc;
DMA2_Stream4->NDTR = 3;
DMA2_Stream4->CR = (0u<<DMA_SxCR_CHSEL_Pos)      // channel 0
   | DMA_SxCR_MINC | DMA_SxCR_CIRC
   | (1u<<DMA_SxCR_MSIZE_Pos) | (1u<<DMA_SxCR_PSIZE_Pos)  // 16-bit
   | DMA_SxCR_EN;
ADC1->CR2 |= ADC_CR2_SWSTART;
```
`adc[0..2]` then continuously holds VBAT/Current/RSSI counts. Convert: `volts = adc*3.3/4096 * divider`.
> M7 cache: if you read `adc[]` and it was DMA-filled, either make it non-cacheable (MPU) or invalidate D-cache. For a small 16-bit telemetry buffer the MPU-non-cacheable approach is cleanest.

VREFINT / temp sensor enabled via `ADC->CCR` (common reg) if you want absolute VDDA calibration.
