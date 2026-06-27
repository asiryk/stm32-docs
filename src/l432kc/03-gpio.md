# STM32L432KC — GPIO

GPIO on AHB2, base `0x4800_0000`, port stride `0x400`. Ref RM0394 §8. CMSIS: `GPIOA->...`.
**Always enable the port clock first:** `RCC->AHB2ENR |= RCC_AHB2ENR_GPIOBEN;`

## Registers (per port, 32-bit)
| Reg | Off | Purpose |
|-----|-----|---------|
| MODER | 0x00 | 2 bits/pin: 00 input, 01 output, **10 alternate fn**, 11 analog (reset: analog for most) |
| OTYPER | 0x04 | 1 bit/pin: 0 push-pull, 1 open-drain |
| OSPEEDR | 0x08 | 2 bits/pin: 00 low … 11 very high |
| PUPDR | 0x0C | 2 bits/pin: 00 none, 01 pull-up, 10 pull-down |
| IDR | 0x10 | read input |
| ODR | 0x14 | read/write output |
| **BSRR** | 0x18 | atomic set (low 16) / reset (high 16) — use this for output |
| AFRL/AFRH | 0x20/0x24 | 4 bits/pin: alternate function AF0–AF15 |
| BRR | 0x28 | atomic reset |

## Output (LED on PB3)
```c
RCC->AHB2ENR |= RCC_AHB2ENR_GPIOBEN;
GPIOB->MODER  = (GPIOB->MODER & ~(3u<<(3*2))) | (1u<<(3*2)); // PB3 = output
GPIOB->OTYPER &= ~(1u<<3);                                    // push-pull
// drive:
GPIOB->BSRR = (1u<<3);        // set PB3 high  (LED on)
GPIOB->BSRR = (1u<<(3+16));   // reset PB3 low (LED off)
GPIOB->ODR ^= (1u<<3);       // toggle
```

## Alternate function (e.g. USART2 on PA2/PA15)
1. `MODER` pin = `10` (AF).
2. Select AF number in `AFRL` (pins 0–7) or `AFRH` (pins 8–15), 4 bits/pin.
3. Set OTYPER/OSPEEDR/PUPDR as the peripheral needs.

```c
// PA2 -> USART2_TX (AF7)
RCC->AHB2ENR |= RCC_AHB2ENR_GPIOAEN;
GPIOA->MODER = (GPIOA->MODER & ~(3u<<(2*2))) | (2u<<(2*2));   // AF mode
GPIOA->AFR[0] = (GPIOA->AFR[0] & ~(0xFu<<(2*4))) | (7u<<(2*4)); // AF7 on pin2
GPIOA->OSPEEDR |= (3u<<(2*2));                                 // very high speed
```

**Finding AF numbers:** the AF mapping (which AF# = which peripheral per pin) is in the **datasheet** "Alternate function" table, not the RM. Grep:
```
grep -niE "PA2|PA15|PA9" _src/datasheet.txt | grep -i USART
```
Common: USART1/2/3 = AF7, SPI1 = AF5, I2C1 = AF4, TIM1/2 = AF1.

## Reading a pin / button
```c
GPIOx->MODER  = ... input (00);
GPIOx->PUPDR  = ... pull-up (01);
if (GPIOx->IDR & (1u<<pin)) { ... }
```
EXTI external interrupts: route pin→EXTI line via `SYSCFG->EXTICR[]`, then EXTI IMR/RTSR/FTSR + NVIC. See `04-nvic-systick.md`.
