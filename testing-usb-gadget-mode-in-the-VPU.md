first, you need to stop the VPU from booting from SPI flash

the 1st and simplest way, is to just brick the SPI flash, flash it with an image that isnt signed correctly or just erase the whole chip

the 2nd way, is to use https://github.com/librerpi/rpi-open-firmware/blob/master/docs/otp.txt#L51-L68 and [otp_write](https://github.com/librerpi/lk/blob/vc4/platform/bcm28xx/otp/otp.c#L51) make SPI booting optional
you can then just hold a button on the GPIO header, to prevent the pi from booting via SPI

you can then use https://github.com/raspberrypi/usbboot to push a properly signed `bootcode.bin` over to the rpi

i have also confirmed, that if you only corrupt the `bootcode.bin` in SPI, and leave the `memsys??.bin` files intact, and then push the official `bootcode.bin` (after extracting from the SPI) using usbboot, the rpi4 will boot normally, though you may not be able to provide enough amps for the arm to boot fully