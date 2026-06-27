# STM32F745 — USART/UART

F7 USART is the **same "modern" peripheral as the L4** (ISR/RDR/TDR, not SR/DR). Full register/init explanation in `../l432kc/05-uart.md`. F745 specifics below.

## The 7 ports and their pins (this board)
| UART | Base | TX | RX | Bus / clock |
|------|------|----|----|-------------|
| USART1 | 0x4001_1000 | PA9 | PA10 | APB2 (108 MHz) |
| USART2 | 0x4000_4400 | PD5 | PD6 | APB1 (54 MHz) |
| USART3 | 0x4000_4800 | PB10 | PB11 | APB1 (54 MHz) |
| UART4 | 0x4000_4C00 | PA0 | PA1 | APB1 |
| UART5 | 0x4000_5000 | PC12 | PD2 | APB1 |
| USART6 | 0x4001_1400 | PC6 | PC7 | APB2 |
| UART7 | 0x4000_7800 | PE8 | PE7 | APB1 |
All TX/RX pins are **AF7** except UART4/5/7/8 which are often **AF8** — verify per pin in the datasheet AF table.

## Baud (oversampling 16)
`BRR = f_CK / baud`. f_CK = the APB clock feeding that USART (USART1/6 = 108 MHz, others = 54 MHz), unless remapped via `RCC->DCKCFGR2` USARTxSEL.
- USART1 @115200: `BRR = 108000000/115200 ≈ 938`
- USART3 @115200: `BRR = 54000000/115200 ≈ 469`

## Typical FC uses on this board
- **DJI O4** air unit: one UART at 115200 running MSP DisplayPort (OSD) + MSP telemetry. (Pick UART1/2 per the leaflet.)
- **ELRS/CRSF receiver**: a UART at 420000 baud, half-duplex or separate TX/RX.
- **GPS**: a UART at 9600/115200 (NMEA/UBX).
- **SmartAudio/Tramp VTX**: a TX pin.
USART3 is the only port with **full RX+TX DMA** — good for the highest-rate link (e.g. CRSF). Others have TX DMA only; UART5/7 none (poll or RXNE IRQ).

## Init: identical to L4 (see that file), just different base + AF + f_CK
```c
RCC->APB2ENR |= RCC_APB2ENR_USART1EN;
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;       // PA9/PA10
// PA9,PA10 = AF7
USART1->BRR = 108000000u/115200u;
USART1->CR1 = USART_CR1_TE | USART_CR1_RE | USART_CR1_UE;
```
For CRSF (half-duplex on one pin) set `CR3 HDSEL`. For inverted SBUS set `CR2 RXINV/TXINV` + `CR1 M`/parity as needed.
