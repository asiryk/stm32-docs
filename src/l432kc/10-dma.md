# STM32L432KC — DMA

DMA1 = `0x4002_0000`, DMA2 = `0x4002_0400` (AHB1). 7 channels each. Ref RM0394 §11. CMSIS `DMA1->`, `DMA1_Channel1->`.

> L4 uses the **channel + request-mux (CSELR)** model (not the F4/F7 stream+channel model). Each DMA channel has registers; the peripheral request is selected via `DMA1_CSELR->CSELR`.

## Per-channel registers (`DMA1_Channelx`)
| Reg | Purpose |
|-----|---------|
| CCR | EN(0), TCIE(1), HTIE(2), TEIE(3), DIR(4) (0=periph→mem read), CIRC(5), PINC(6), MINC(7), PSIZE[9:8], MSIZE[11:10], PL[13:12] priority, MEM2MEM(14) |
| CNDTR | number of items |
| CPAR | peripheral address |
| CMAR | memory address |

Status in `DMA1->ISR`, clear via `DMA1->IFCR` (TCIF/HTIF/TEIF/GIF per channel).

## Setup (peripheral → memory, e.g. USART2 RX)
```c
RCC->AHB1ENR |= RCC_AHB1ENR_DMA1EN;
// select request: DMA1_CSELR->CSELR field for that channel = USART2_RX request number
DMA1_Channel6->CPAR  = (uint32_t)&USART2->RDR;
DMA1_Channel6->CMAR  = (uint32_t)rxbuf;
DMA1_Channel6->CNDTR = sizeof(rxbuf);
DMA1_Channel6->CCR = DMA_CCR_MINC | DMA_CCR_CIRC | DMA_CCR_TCIE | DMA_CCR_EN;
USART2->CR3 |= USART_CR3_DMAR;
```
The **channel↔peripheral request** mapping (which channel can serve USART2_RX, and the CSELR value) is in RM0394 "DMA request mapping" table. Grep `_src/rm0394-reference.txt` for `DMA request` / `CSELR`.

> Contrast with F745 (`../f745/10-dma.md`) which uses DMA1/2 **streams** (8 each) with a channel-select field, and the board hwdef already lists the exact stream/channel per pin.
