**Caution: You will overwrite the DFU Bootloader**
You wont be able to flash any hex file with [Flip](http://www.atmel.com/tools/flip.aspx) via DFU any more.
But via avr-dude instead. You can switch back to DFU later.

Read the installing instructions carefully, double check connections and __don't panic__!**
It might be possible that you don't have a 16u2 on your Arduino board, if its a cheap clone.
It might also be possible that your ICSP header of the 16u2 is flipped 180 degrees on some unofficial boards.

**If anything goes wrong while burning the bootloader you can 'brick' your Arduino.**
In this case bricking 'only' means that you cannot use your Arduino's 16u2 USB-Serial bridge any more (and programming via USB too).
Then you need a second working Arduino to burn the bootloader again. Normally this should not happen.

**You have three options to burn the new bootloader (choose a if you are unsure):**
* [a) Burn it with the main MCU (328/2560) on a standalone Arduino Uno/Mega](https://github.com/NicoHood/HoodLoader2/wiki/Installation-sketch-%28standalone-Arduino-Uno-Mega%29)
* [b) Burn it from any other Arduino with the installation sketch](https://github.com/NicoHood/HoodLoader2/wiki/Burn-the-bootloader-from-another-Arduino)
* [c) Burn with an ISP (advanced users)](https://github.com/NicoHood/HoodLoader2/wiki/Burning-the-bootloader-via-ISP-%28advanced%29)

### Updating HoodLoader2 to a newer version

Updating to a newer HoodLoader2 version just works like the first install.
Upload the installation sketch and follow the instructions again.

For the HID Project read the updating instructions carefully since they might change from version to version.
Also ensure that your HoodLoader2 board definitions (the avr/ folder) is up to date when you use the newest HID-Project.

**Updating to 2.0.3 just burn the new HoodLoader2.0.3, install the new drivers(for 32u2, 8u2, at90usb162 only) and update to the newest HID Project.**
