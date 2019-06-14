# SSP microcontroller

## Common

SSP microcontroller consists of 
 * SSP processr
 * 256 words memory
 * 4 digit 7-segment display driver

## Memory map

Actual memory size: **0x0100** words. It is changeable.

Constants are:
 * **Entry point** - 0x0020
 * **x4seg7 port** - 0x0010

### Actual memory map:

|     address     |    description    |
|:---------------:|:-----------------:|
| 0x0000 - 0x0009 |      reserved     |
|      0x0010     |    4x7seg port    |
| 0x0011 - 0x0019 |      reserved     |
|      0x0020     |    entry point    |
| 0x0021 - 0x00FD | common memory     |
|      0x00FE     | start stack point |
|      0x00FF     |      reserved     |