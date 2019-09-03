## RLS MR080 Axial magnetic ring
## RLS RLC2IC Incremental Magnetic Encoder

## RS-422
## LSI LS7366R 32-bit Quadrature Counter
### Setup
SPI connection:\
MSB First, Mode 0.\
### Usage
You can read or write the chip registers, but not both in the same SPI transaction.  You must terminate SS before a new transaction.\
\
You can send 1-5 bytes per transaction.\
\
On Startup:\
clear counter\
set MDR0\
set MDR1

MDR0:  0  0   1 0   0 0   1 1


MDR1:  0 0 0 0 x  0  (11 1 byte, 10 2 byte, 10 3 bytes, 00 4 bytes)
       0 0 0 0 x 0 10 (3 bytes)

Status read:
bit 0 = counter sign

to read:
Read CNTR
read STR (for sign)