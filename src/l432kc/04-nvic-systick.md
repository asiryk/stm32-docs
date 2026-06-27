# STM32L432KC — NVIC, SysTick, EXTI (Cortex-M4 core)

Core peripherals at PPB `0xE000_0000`. Defined in CMSIS `core_cm4.h` (`NVIC->`, `SysTick->`, `SCB->`). Ref: PM0214 (`_src/pm0214-cortexm4.txt`).

## Vector table
- At reset, VTOR = 0 → vectors read from `0x0000_0000` which aliases flash `0x0800_0000`.
- Entry 0 = initial MSP, entry 1 = Reset_Handler, then 14 system exceptions, then IRQ0… in `RCC`/peripheral order.
- IRQ numbers: grep `_src/stm32l432xx.h` for the `IRQn_Type` enum (e.g. `USART2_IRQn`, `EXTI0_IRQn`, `DMA1_Channel1_IRQn`, `TIM2_IRQn`).

## Enable an interrupt
```c
NVIC_SetPriority(USART2_IRQn, 5);   // priority (lower = higher urgency)
NVIC_EnableIRQ(USART2_IRQn);        // NVIC->ISER
__enable_irq();                     // global (cps), usually already on after reset
```
ISR name must match the vector table symbol (e.g. `void USART2_IRQHandler(void)`), provided by your startup file. Priority grouping via `SCB->AIRCR` (default: all bits = preemption).

## SysTick (1 ms tick)
24-bit down-counter from core clock. At 80 MHz, 1 ms = 80000 ticks.
```c
SysTick->LOAD = 80000u - 1u;
SysTick->VAL  = 0;
SysTick->CTRL = SysTick_CTRL_CLKSOURCE_Msk   // use HCLK (not HCLK/8)
              | SysTick_CTRL_TICKINT_Msk      // IRQ on reload
              | SysTick_CTRL_ENABLE_Msk;
// void SysTick_Handler(void){ ms_ticks++; }
```
For blocking microsecond delays without IRQ, you can busy-poll `SysTick->VAL` or use `DWT->CYCCNT` (enable via `CoreDebug->DEMCR |= TRCENA`, `DWT->CTRL |= 1`).

## EXTI (pin interrupt)
1. `RCC->APB2ENR |= RCC_APB2ENR_SYSCFGEN;`
2. Map pin's port to EXTI line: `SYSCFG->EXTICR[pin/4]` field `(pin%4)*4` = port index (A=0,B=1,…).
3. `EXTI->IMR1 |= (1<<pin);` unmask. Edge: `EXTI->RTSR1` (rising) / `EXTI->FTSR1` (falling).
4. `NVIC_EnableIRQ(EXTIx_IRQn);` — lines 0–4 have own IRQ; 5–9 share `EXTI9_5_IRQn`; 10–15 share `EXTI15_10_IRQn`.
5. In handler: clear pending `EXTI->PR1 = (1<<pin);` (write 1 to clear).

## FPU
M4F FPU is enabled by startup (CPACR CP10/CP11 full access). If writing your own startup: `SCB->CPACR |= (0xF<<20);`. Build with `-mfpu=fpv4-sp-d16 -mfloat-abi=hard`.
