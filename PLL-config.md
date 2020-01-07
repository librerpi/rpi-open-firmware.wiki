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

# as seen by linux
linux is configured to view most of the PLL's and control some of them
`cat /sys/kernel/debug/clk/clk_summary` will show the entire tree of PLL's and what they are currently set to

here is a sample from an rpi4:
```
                                 enable  prepare  protect                                duty
   clock                          count    count    count        rate   accuracy phase  cycle
---------------------------------------------------------------------------------------------
 otg                                  0        0        0   480000000          0     0  50000
 osc                                  5        5        0    54000000          0     0  50000
    tsens                             1        1        0     3375000          0     0  50000
    otp                               0        0        0    13500000          0     0  50000
    timer                             0        0        0     1000000          0     0  50000
    plld                              5        5        0  2999999988          0     0  50000
       plld_dsi1                      1        1        0    11718750          0     0  50000
       plld_dsi0                      1        1        0    11718750          0     0  50000
       plld_per                       3        3        0   749999997          0     0  50000
          emmc2                       1        1        0    99999999          0     0  50000
          uart                        1        1        0    47999999          0     0  50000
       plld_core                      1        1        0   599999998          0     0  50000
    pllc                              5        5        0  2999999988          0     0  50000
       pllc_per                       1        1        0   599999998          0     0  50000
          emmc                        0        0        0   199999999          0     0  50000
       pllc_core2                     1        1        0    11718750          0     0  50000
       pllc_core1                     1        1        0    11718750          0     0  50000
       pllc_core0                     2        2        0   499999998          0     0  50000
          vpu                         3        3        0   500000000          0     0  50000
             aux_spi2                 0        0        0   500000000          0     0  50000
             aux_spi1                 0        0        0   500000000          0     0  50000
             aux_uart                 0        0        0   500000000          0     0  50000
             peri_image               0        0        0   500000000          0     0  50000
    pllb                              2        2        0  2999999988          0     0  50000
       pllb_arm                       1        1        0   599999998          0     0  50000
    plla                              2        2        0  2999999988          0     0  50000
       plla_ccp2                      0        0        0    11718750          0     0  50000
       plla_dsi0                      0        0        0    11718750          0     0  50000
       plla_per                       0        0        0    11718750          0     0  50000
       plla_core                      2        2        0   499999998          0     0  50000
          h264                        0        0        0   499999998          0     0  50000
          isp                         0        0        0   499999998          0     0  50000
          v3d                         1        1        0    31257631          0     0  50000
```