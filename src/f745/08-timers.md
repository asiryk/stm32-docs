# STM32F745 — timers, DShot motor output, RC input

Timer register model = same as L4 (`../l432kc/08-timers.md`). Here: how the **4-in-1 ESC** and **RC input** map to timers on this board, and DShot.

## Motor → timer channel map (primary 4)
| Motor | Pin | Timer | Channel | AF | DMA (for DShot) |
|-------|-----|-------|---------|----|-----------------|
| M1 | PB0 | TIM3 | CH3 | AF2 | DMA1 Stream7 Ch5 |
| M2 | PB1 | TIM3 | CH4 | AF2 | DMA1 Stream2 Ch5 |
| M3 | PE9 | TIM1 | CH1 | AF1 | DMA2 Stream3 Ch6 |
| M4 | PE11 | TIM1 | CH2 | AF1 | DMA2 Stream6/2 Ch6 |
TIM3 is on APB1 → timer clock 108 MHz. TIM1 is on APB2 → timer clock 216 MHz. **Account for the different timer clocks when computing ARR for the same DShot bitrate on TIM1 vs TIM3.**

## PWM (simple, e.g. servo/old ESC) 
1 MHz tick, 50 Hz frame, 1000–2000 µs pulse — see L4 PWM example; for TIM1 also set `BDTR.MOE`.

## DShot (digital ESC protocol — what AM32 expects)
DShot encodes 16 bits as PWM pulses at a fixed bit period; you DMA a per-bit duty array into `TIMx->CCRn` via the timer's DMA request, one timer update per bit.
- DShot300 = 300 kbit/s → bit period = T_timerclk×(ARR+1). Pick ARR so `(ARR+1) = f_tim / 300000`.
  - TIM1 (216 MHz): ARR+1 = 720. TIM3 (108 MHz): ARR+1 = 360.
- Bit "0" ≈ 37% high, bit "1" ≈ 75% high → CCR = round(0.37×period) or 0.75×period.
- Frame = 11 throttle bits + 1 telemetry + 4 CRC = 16 bits, MSB first, plus a reset/idle gap.
- DMA: build a `uint32_t dshot[16+pad]` of CCR values, enable `TIMx->DIER |= CCxDE` (capture/compare DMA), point the stream at `&TIMx->CCRn`, trigger per update. **M7: clean D-cache on the buffer before DMA.**
- The hwdef lists the exact DMA stream/channel per motor pin (table above) — use those; they're conflict-free.

> Alternative the board supports: `dshot_bitbang` (GPIO + timer, no per-channel DMA) — BF config has it OFF here, so use timer-DMA DShot.

## RC input
PPM/serial-RX header = PE13 (TIM1_CH3) — usable as input capture for PPM, or just use a UART for SBUS/CRSF (preferred). For input capture see L4 timers doc.

## LED strip (WS2812) 
PD12 = TIM4_CH1 (AF2), DMA1 Stream0 Ch2 — same timer-DMA-to-CCR technique as DShot, 800 kHz bit clock.
