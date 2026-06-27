# STM32L432KC — SPI

SPI1 = `0x4001_3000` (APB2). Ref RM0394 §40. CMSIS `SPI1->`. Up to PCLK/2.

## Registers
| Reg | Off | Key bits |
|-----|-----|----------|
| CR1 | 0x00 | CPHA(0), CPOL(1), MSTR(2), BR[5:3] (÷2…÷256), SPE(6), LSBFIRST(7), SSI(8), SSM(9), RXONLY(10), BIDI |
| CR2 | 0x04 | DS[11:8] data size (0111=8-bit), SSOE(2), FRXTH(12), TXDMAEN(1), RXDMAEN(0), NSSP |
| SR  | 0x08 | RXNE(0), TXE(1), BSY(7), OVR(6), FTLVL/FRLVL |
| DR  | 0x0C | data (byte access for 8-bit + FRXTH) |

## Master init (8-bit, software NSS)
```c
RCC->APB2ENR |= RCC_APB2ENR_SPI1EN;
// GPIO: SCK/MISO/MOSI = AF5, plus a GPIO CS you drive manually
SPI1->CR1 = SPI_CR1_MSTR | (3u<<SPI_CR1_BR_Pos) // f_PCLK/16
          | SPI_CR1_SSM | SPI_CR1_SSI;          // software slave mgmt, NSS high
SPI1->CR2 = (7u<<SPI_CR2_DS_Pos) | SPI_CR2_FRXTH; // 8-bit frames, RXNE at 1 byte
SPI1->CR1 |= SPI_CR1_SPE;

uint8_t spi_xfer(uint8_t b){
    *(volatile uint8_t*)&SPI1->DR = b;          // 8-bit write (important: byte access)
    while(!(SPI1->SR & SPI_SR_RXNE));
    return *(volatile uint8_t*)&SPI1->DR;
}
```
**8-bit gotcha:** write/read `DR` with an **8-bit** access (`*(volatile uint8_t*)`), else the FIFO packs two bytes. Set `FRXTH` so RXNE asserts at 1 byte.

## CPOL/CPHA modes
- Mode 0: CPOL=0 CPHA=0 (most common, e.g. many sensors)
- Mode 3: CPOL=1 CPHA=1
Set BR for the slave's max clock. Manual CS: pull a GPIO low before the transfer, high after.

## DMA
Set `CR2 TXDMAEN/RXDMAEN`, route DMA channels to `&SPI1->DR`. For RX-DMA you typically also run TX-DMA (or dummy bytes) to clock the bus.
