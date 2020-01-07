there are 5 main PLL's on the rpi SoC:
* PLLA
* PLLB
* PLLC
* PLLD
* PLLH

most (maybe all?) are fed from the main crystal oscillator for the system (`19.2mhz` on models 1-3, `54mhz` on rpi4)

the 5 main PLL's are used to multiply the crystal freq up to a higher intermediate freq 

the frequency of a given PLL is controlled by 4 main factors:
* the `A2W_PLL?_FRAC` register
* the `NDIV` and `PDIV` values (held within `A2W_PLL?_CTRL`)
* an extra /2 phase (a bit in `A2W_PLL?_ANA1`)

ndiv and frac are combined to create either a fixed-point 10bit.20bit number or a 8bit.20bit number

the final frequency output of a PLL is: `XTAL * (NDIV + (FRAC / 2^20)) * PDIV * DOUBLE`

for example, when the rpi4 boots `start4.elf` over tftp, PLLC has the following config:
```
ANA1 0x00118000
CTRL 0x00021037
FRAC 582544
```
for PLLA to PLLD, `NDIV` is the lower 10bits of the CTRL register, so NDIV is `0x37` or `55` decimal
`PDIV` is held in bits `14:12` (3 bit int) so its `1`

`55 + (582544 / (1 << 20)) == 55.55555725097656` (converting `FRAC` and `NDIV` into a float)

that means PLLC is running at `54 * (55 + (582544 / (1 << 20))) * 1 * 1` or 3ghz


there is then a large number of divisor only PLL channels which either have a fixed or selectable input, and divide the clock down by a whole integer