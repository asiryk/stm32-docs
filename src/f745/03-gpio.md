# STM32F745 — GPIO

GPIO on AHB1, base `0x4002_0000`, stride `0x400`. **Register model is identical to the L4** — see `../l432kc/03-gpio.md` for the full MODER/OTYPER/OSPEEDR/PUPDR/BSRR/AFR explanation. Differences below.

## Differences from L432
- Clock enable is on **AHB1**: `RCC->AHB1ENR |= RCC_AHB1ENR_GPIOEEN;` (e.g. gyro port E).
- Ports A…K available (board uses A,B,C,D,E).
- Same `BSRR` atomic set/reset, same `AFR[0]/AFR[1]` (AF0–15).

## Board AF numbers (from hwdef/BF, already resolved)
| Pin | Function | AF |
|-----|----------|----|
| PE2/5/6 | SPI4 SCK/MISO/MOSI | AF5 |
| PA5/6/7 | SPI1 SCK/MISO/MOSI | AF5 |
| PB13/14/15 | SPI2 SCK/MISO/MOSI | AF5 |
| PB6/PB7 | I2C1 SCL/SDA | AF4 (open-drain!) |
| PA9/PA10 | USART1 TX/RX | AF7 |
| PB10/PB11 | USART3 TX/RX | AF7 |
| PB0/PB1 | TIM3_CH3/CH4 (motors) | AF2 |
| PE9/PE11 | TIM1_CH1/CH2 (motors) | AF1 |
| PD12 | TIM4_CH1 (LED strip) | AF2 |

## Quick template (gyro SPI4 pins, port E)
```c
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOEEN;
// PE2,PE5,PE6 = AF5 (SPI4), PE4 = output (CS), PE1 = input (EXTI)
for (int p : {2,5,6}) { GPIOE->MODER = (GPIOE->MODER & ~(3u<<(p*2))) | (2u<<(p*2)); }
GPIOE->AFR[0] = (GPIOE->AFR[0] & ~((0xFu<<(2*4))|(0xFu<<(5*4))|(0xFu<<(6*4))))
              | (5u<<(2*4))|(5u<<(5*4))|(5u<<(6*4));
GPIOE->OSPEEDR |= (3u<<(2*2))|(3u<<(5*2))|(3u<<(6*2));     // very high speed
GPIOE->MODER  = (GPIOE->MODER & ~(3u<<(4*2))) | (1u<<(4*2)); // PE4 CS output
GPIOE->BSRR = (1u<<4);                                       // CS idle high
```
> I2C pins (PB6/PB7) must be **open-drain** (`OTYPER |= bits`) with pull-ups.
