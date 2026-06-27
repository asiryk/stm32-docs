# STM32L432KC — ADC

ADC1 = `0x5004_0000` (AHB2). 12-bit SAR. Ref RM0394 §16. CMSIS `ADC1->`, common regs `ADC1_COMMON`/`ADC123_COMMON`.

## Bring-up sequence (L4 ADC needs explicit exit from deep-power-down + calibration)
```c
RCC->AHB2ENR |= RCC_AHB2ENR_ADCEN;
// pick ADC clock: RCC->CCIPR ADCSEL = SYSCLK or PLLSAI1; or common CKMODE
ADC1->CR &= ~ADC_CR_DEEPPWD;        // exit deep power-down
ADC1->CR |= ADC_CR_ADVREGEN;        // enable internal regulator
// wait ~20 µs for regulator startup
ADC1->CR |= ADC_CR_ADCAL;           // calibrate (single-ended)
while(ADC1->CR & ADC_CR_ADCAL);
ADC1->ISR |= ADC_ISR_ADRDY;
ADC1->CR  |= ADC_CR_ADEN;           // enable
while(!(ADC1->ISR & ADC_ISR_ADRDY));
```

## Single conversion
```c
ADC1->SMPR1/2 = ...;                // sampling time per channel
ADC1->SQR1 = (channel<<6);          // L=1 conversion, SQ1=channel
ADC1->CR |= ADC_CR_ADSTART;
while(!(ADC1->ISR & ADC_ISR_EOC));
uint16_t v = ADC1->DR;
```

## GPIO for analog
Set the pin `MODER = 11` (analog) and connect to analog switch (`ADC1->...` / GPIO ASCR on L4: `GPIOx->ASCR |= (1<<pin)` to connect analog switch).

## Continuous + DMA (for vbat/current-style sampling)
Set `CFGR CONT` (continuous) + `CFGR DMAEN`/`DMACFG` (circular). Same pattern used on the F745 FC for battery/current monitoring — see `../f745/09-adc.md`. VREFINT/temp channels available via `ADCx_COMMON CCR`.
