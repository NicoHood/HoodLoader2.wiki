~~HoodLoader2 seems to have problems to work properly on some USB hubs.~~

~~Baud 57600 cannot be used in bootloader mode since its used for CDC programming.~~

The main MCU will always reset on a 16u2 reprogramming. There is no way to fix this (yet).

The HoodLoader2 only ensures that you can upload sketches to the MCUs.
If your USB HID device causes any problem please check the HID Project for known bugs/updates.

~~The Magic BootKey is not stored properly in ram and may cause errors. This is a general Arduino
Software problem, we have to do this to keep compatible. Normally there shouldn't be any noticeable error.
This bug has a workaround in the HID Project so it wont matter any ways. Just want to mention it here.~~