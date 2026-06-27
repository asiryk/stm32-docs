# STM32L432KC — timers (PWM, time-base, input capture)

TIM1 (advanced, APB2 `0x4001_2C00`), TIM2 (32-bit GP, APB1 `0x4000_0000`), TIM6/7 (basic), TIM15/16 (GP). Ref RM0394 §26–31.

## Time base
f_tick = f_TIMclk / (PSC+1); update period = (ARR+1) ticks.
> **APB timer-clock doubling:** if an APBx prescaler ≠ /1, the timer clock = 2×PCLKx. With all prescalers /1 at 80 MHz, timer clock = 80 MHz.

```c
RCC->APB1ENR1 |= RCC_APB1ENR1_TIM2EN;
TIM2->PSC = 80-1;        // 80 MHz/80 = 1 MHz tick (1 µs)
TIM2->ARR = 1000-1;      // 1 kHz update (1 ms)
TIM2->DIER = TIM_DIER_UIE;          // update IRQ
TIM2->CR1 = TIM_CR1_CEN;
// void TIM2_IRQHandler(void){ if(TIM2->SR & TIM_SR_UIF){ TIM2->SR=~TIM_SR_UIF; ... } }
```

## PWM output
```c
TIM2->PSC = 80-1;  TIM2->ARR = 1000-1;     // 1 kHz PWM
TIM2->CCR1 = 250;                           // 25% duty
TIM2->CCMR1 = (6u<<TIM_CCMR1_OC1M_Pos) | TIM_CCMR1_OC1PE; // PWM mode 1 + preload
TIM2->CCER  = TIM_CCER_CC1E;                // enable CH1 output
TIM2->CR1  |= TIM_CR1_ARPE;
TIM2->EGR   = TIM_EGR_UG;                    // load shadow regs
TIM2->CR1  |= TIM_CR1_CEN;
// route the channel pin: MODER=AF, AFRx = TIMx AF (often AF1/AF2 — check datasheet)
```
**Advanced timers (TIM1):** also need `TIM1->BDTR |= TIM_BDTR_MOE;` (main output enable) or no output appears.

## Input capture (measure pulse/frequency)
Configure `CCMR1` CCxS = input, map TIx; set edge in `CCER` (CCxP/CCxNP); enable `CCxE`; read `CCRx` on capture (`CCxIF` in SR). For PWM-input mode use two channels (one rising, one falling) on the same TI.

This is the same machinery used for **DShot/PWM motor output** and **RC input capture** on the F745 FC — see `../f745/08-timers.md`.
