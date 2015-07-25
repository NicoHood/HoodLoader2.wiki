HoodLoader2 is a __bootloader__ not a firmware. It replaces the DFU bootloader with a CDC bootloader + USB-Serial.
The CDC bootloader allows to reprogram the 16u2 while the USB-Serial bridges allows to reprogram the 328/2560.
So in bootloader mode your Arduino acts like its used to, except baud 57600 which is used for the CDC bootloader.

The main advantage is to **flash the 16u2 with custom programs, also via the Arduino IDE**.
HoodLoader2 comes with full Arduino compatible USB-Core (see [HID Project](https://github.com/NicoHood/HID))
to create your very own custom programs with the normally unused 16u2 USB chip.

![HoodLoader2](pictures/header.jpg)

####HoodLoader2 features:
* Bootloader features:
 * CDC Bootloader for the 8u2/16u2/32u2/32u4 (to upload .hex files via avr-dude/Arduino IDE)
 * USB-Serial Bridge/programming of the 328/2560
 * Improved reset features (watchdog reset, double tab reset)
* No drivers needed for the HoodLoader2 itself (default Arduino Uno/Mega drivers)
* Self flashing sketch to burn the HoodLoader2 to the 16u2 (modified version from Nick Gammon)
* Software integration for the [HID Project](https://github.com/NicoHood/HID)
* Up to 2M baud rate, full duplex (since 2.0.5)
* Also supports AtMega32u4 (no lock byte support, since 2.0.5)
* EEPROM programming support for 32u2 (since 2.0.5)

**Normally every Uno/Mega R3 has a 16u2.** Earlier versions had an 8u2
and some online shops even sell the bigger 32u2 (I've got two of them :D).
It might be possible that you don't have a 16u2 on your Arduino board, if its a cheap clone.
HoodLoader2 is not (yet) compatible with Arduino Due. Want Due support? Contact me.

| 8/16/32u2 Flash | Bootloader (4kb)                            | Program (4/12/28kb)    |
|:----------------|:--------------------------------------------|:-----------------------|
| Before          | DFU Bootloader (via Flip)                   | USB-Serial Firmware    |
| After           | HoodLoader2 (CDC Bootloader + USB-Serial)   | Custom Sketch/Firmware |

####[HID Project](https://github.com/NicoHood/HID) features (for HoodLoader2):
* Arduino IDE integration + programming with the 16u2 (USB-Core)
* IDE examples for HID devices (Mouse, Keyboard, Gamepad, Media/System Keys)
* IDE example for a working Serial + Keyboard demonstration
* IDE example for PWM demonstration
* IDE example USB-Serial demo (equal to original firmware)
* IDE example for 16u2 as ISP
* IDE example for 16u2 - 328/2560 communication (HoodLoader1 technique)
* IDE example for 16u2 - 328/2560 communication via newer HID Bridge
* Newer features are listed in the [HID Project wiki](https://github.com/NicoHood/HID/wiki/Features) itself.

####[16u2 features/limitations](http://www.atmel.com/devices/atmega16u2.aspx) on a normal Uno/Mega R3:
* 16kb flash (minus 4kb for the HoodLoader2) (8 for a 8u2, 32 for a 32u2)
* 500 bytes Ram 8u2 and 16u2 (1000 bytes Ram for a 32u2)
* 500 bytes EEPROM 8u2 and 16u2 (1000 bytes EEPROM for a 32u2)
* 4 usable USB Endpoints: CDC Serial, HID, MIDI (not all at once)
* 176 bytes DPRAM (ram for USB endpoints, double bank possible)
* 8 and 16 bit timer
* 2 status LEDs (PD4 RX + PD5 TX)
* 7 usable i/o pins with PCINT, SPI and 1PWM (3 pin SPI header + additional 4 pin header)
* HW Serial connected to Serial0 of the 328/2560
* PD7 connected to RESET of the 328/2560
* Not all pins are broken out (SS, INT, etc)
* No I2C (u2 series doesn't have TWI) but Serial (to 328/2560) and SPI (master only)
* No analogue pins
* No USB-Serial bridge at baud 57600 possible, used for CDC self reprogramming

