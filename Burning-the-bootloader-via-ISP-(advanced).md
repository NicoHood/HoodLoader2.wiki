
This is for advanced users who want to burn the bootloader with an external ISP directly.
You can do this with your program if choice (e.g. avr-dude) or use the Arduino IDE and
select the correct MCU, board, bootloader, programmer and hit "burn bootloader".

```
HoodLoader2 Fuses:
low_fuses=0xFF
high_fuses=0xD8
extended_fuses=0xFC
unlock_bits=0x3F
lock_bits=0x2F


Official DFU + USB-Serial Fuses:
low_fuses=0xEF
high_fuses=0xD9
extended_fuses=0xF4
unlock_bits=0x3F
lock_bits=0xCF
```

### Updating HoodLoader2 to a newer version

Updating to a newer HoodLoader2 version just works like the first install.
Upload the installation sketch and follow the instructions again.

For the HID Project read the updating instructions carefully since they might change from version to version.
Also ensure that your HoodLoader2 board definitions (the avr/ folder) is up to date when you use the newest HID-Project.

**Updating to 2.0.3 just burn the new HoodLoader2.0.3, install the new drivers(for 32u2, 8u2, at90usb162 only) and update to the newest HID Project.**
