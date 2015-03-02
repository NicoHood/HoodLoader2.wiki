**Caution: You will overwrite the DFU Bootloader**
You wont be able to flash any hex file with [Flip](http://www.atmel.com/tools/flip.aspx) via DFU any more.
Instead you can use avr-dude to flash .hex files to your 16u2 or 328/2560.
You can burn the old DFU bootloader again if you want to.

Read the installing instructions carefully, double check connections and __don't panic__!
It might be possible that you don't have a 16u2 on your Arduino board, if its a cheap clone.
It might also be possible that your ICSP header of the 16u2 is flipped 180 degrees on some unofficial boards.

**If anything goes wrong while burning the bootloader you can 'brick' your Arduino.**
In this case bricking 'only' means that you cannot use your Arduino's 16u2 USB-Serial bridge any more (and programming via USB too).
Then you need a second working Arduino to burn the bootloader again. Normally this should not happen.

For more help have a look [here](https://github.com/NicoHood/HoodLoader2/wiki/Troubleshoot-FAQ).

**You have three options to burn the new bootloader (choose a if you are unsure):**
* [a) Burn it with the main MCU (328/2560) on a standalone Arduino Uno/Mega](https://github.com/NicoHood/HoodLoader2/wiki/Installation-sketch-%28standalone-Arduino-Uno-Mega%29)
* [b) Burn it from any other Arduino with the installation sketch](https://github.com/NicoHood/HoodLoader2/wiki/Burn-the-bootloader-from-another-Arduino)
* [c) Burn with an ISP (advanced users)](https://github.com/NicoHood/HoodLoader2/wiki/Burning-the-bootloader-via-ISP-%28advanced%29)