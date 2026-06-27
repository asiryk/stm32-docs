# STM32F745 — SPI (gyro + dataflash)

F7 SPI register model = **same as L4** (CR1/CR2 with DS + FRXTH, 8-bit byte access to DR). See `../l432kc/06-spi.md` for the mechanics. Board buses below.

## Buses on this board
| Bus | Base | SCK | MISO | MOSI | CS (GPIO) | Device |
|-----|------|-----|------|------|-----------|--------|
| **SPI4** | 0x4001_3400 | PE2 | PE5 | PE6 | PE4 | **Gyro/Accel** (MPU6000 or ICM-42688-P), INT=PE1 |
| SPI1 | 0x4001_3000 | PA5 | PA6 | PA7 | PA4 | W25Q128 blackbox flash |
| SPI2 | 0x4000_3800 | PB13 | PB14 | PB15 | PB12 | MAX7456 OSD (unused with O4) |
SPI1/SPI4 are APB2 (108 MHz); SPI2 is APB1 (54 MHz). BR field divides that clock.

## Gyro init notes (the part the FC actually depends on)
**Detect chip** by WHO_AM_I:
- MPU6000: reg `0x75` returns `0x68`. Config writes at ≤1 MHz SPI; sensor reads up to 20 MHz.
- ICM-42688-P: reg `0x75` returns `0x47`. SPI up to ~24 MHz.

```c
RCC->APB2ENR |= RCC_APB2ENR_SPI4EN;
// PE2/5/6 AF5, PE4 GPIO CS (see 03-gpio.md)
SPI4->CR1 = SPI_CR1_MSTR | (5u<<SPI_CR1_BR_Pos)   // start slow: 108MHz/64 ~1.7MHz for config
          | SPI_CR1_SSM | SPI_CR1_SSI | SPI_CR1_CPOL | SPI_CR1_CPHA; // mode 3 (MPU6000)
SPI4->CR2 = (7u<<SPI_CR2_DS_Pos) | SPI_CR2_FRXTH;  // 8-bit
SPI4->CR1 |= SPI_CR1_SPE;

// register read: MSB of address set = read
uint8_t reg_read(uint8_t reg){
    GPIOE->BSRR = (1u<<(4+16));                    // CS low
    spi_xfer(reg | 0x80); uint8_t v = spi_xfer(0xFF);
    GPIOE->BSRR = (1u<<4);                          // CS high
    return v;
}
```
After config, you can raise the clock (lower BR) for fast sensor reads (accel/gyro/temp burst). Use SPI4 RX+TX DMA for the burst if you want zero-CPU sampling — remember M7 cache maintenance on the RX buffer (`01-memory-map.md`).

## Dataflash (W25Q128 on SPI1)
Standard 0x9F JEDEC ID, 0x03 read / 0x02 page-program / 0x06 WREN / 0x20 sector-erase. CS = PA4. Used for blackbox logging.
