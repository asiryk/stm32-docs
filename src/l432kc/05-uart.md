# STM32L432KC — USART/UART

USART2 = `0x4000_4400` (APB1), wired to the **ST-LINK Virtual COM port** on PA2(TX)/PA15(RX) — best printf channel. USART1 = `0x4001_3800` (APB2), on Arduino D1/D0 (PA9/PA10). Ref RM0394 §38. CMSIS `USART2->`.

## Register essentials
| Reg | Off | Key bits |
|-----|-----|----------|
| CR1 | 0x00 | UE(0) enable, RE(2) rx, TE(3) tx, RXNEIE(5), TXEIE(7), M0(12)/M1(28) word length, OVER8(15) |
| CR2 | 0x04 | STOP[13:12] |
| CR3 | 0x08 | DMAR(6) rx DMA, DMAT(7) tx DMA |
| BRR | 0x0C | baud divisor |
| ISR | 0x1C | TXE/TXFNF(7), TC(6), RXNE/RXFNE(5), ORE(3) |
| RDR | 0x24 | read received byte |
| TDR | 0x28 | write byte to send |

Note: L4 USART is the "modern" version — `ISR`/`RDR`/`TDR` (not the old F1 `SR`/`DR`).

## Baud rate
Oversampling 16 (OVER8=0): `BRR = f_CK / baud`, where f_CK is the USART kernel clock (default = APB clock via `RCC->CCIPR`).
At PCLK1 = 80 MHz, 115200 baud → `BRR = 80000000/115200 ≈ 694` (0x2B6).

## Init (USART2, 115200 8N1, polled)
```c
RCC->APB1ENR1 |= RCC_APB1ENR1_USART2EN;
RCC->AHB2ENR  |= RCC_AHB2ENR_GPIOAEN;
// PA2=AF7 TX, PA15=AF3 RX  (check datasheet AF table!)
GPIOA->MODER = (GPIOA->MODER & ~((3u<<(2*2))|(3u<<(15*2)))) | (2u<<(2*2))|(2u<<(15*2));
GPIOA->AFR[0] = (GPIOA->AFR[0] & ~(0xFu<<(2*4)))  | (7u<<(2*4));   // PA2 AF7
GPIOA->AFR[1] = (GPIOA->AFR[1] & ~(0xFu<<((15-8)*4))) | (3u<<((15-8)*4)); // PA15 AF3
USART2->BRR = 80000000u/115200u;
USART2->CR1 = USART_CR1_TE | USART_CR1_RE | USART_CR1_UE;

void uart_putc(char c){ while(!(USART2->ISR & USART_ISR_TXE)); USART2->TDR = c; }
int  uart_getc(void){ while(!(USART2->ISR & USART_ISR_RXNE)); return USART2->RDR; }
```
> Verify PA15's USART2_RX AF number in `_src/datasheet.txt` — AF mapping differs per pin (PA15 RX is AF3 on L4).

## RX interrupt
Set `USART2->CR1 |= USART_CR1_RXNEIE;` + `NVIC_EnableIRQ(USART2_IRQn)`. In `USART2_IRQHandler`, read `RDR` (clears RXNE). Clear ORE via `USART2->ICR = USART_ICR_ORECF`.

## DMA TX/RX
Set `CR3 DMAT/DMAR`, point DMA channel at `&USART2->TDR`/`&USART2->RDR`. USART2_TX/RX have fixed DMA channel/request numbers — see `10-dma.md` and the DMA request-mux table (`DMA_CSELR`/`DMAMUX` on L4) in RM0394.
