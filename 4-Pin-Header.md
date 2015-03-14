In order to use all 7 available I/O pins you have to solder the missing 4 pin header.
It might be possible that your Arduino board does not have this header because it is
a) too old or b) not an original Arduino.
It might be possible that you don't have a 16u2 on your Arduino board, if its a cheap clone.
The 4 pin header and also the ISP header [might be flipped](https://github.com/NicoHood/HoodLoader2/wiki/Troubleshoot-FAQ#flipped-isp-header) on non official boards.

TODO picture with unsoldered pin and a circle around

This pin header can be used for example for the [Arduino as ISP](https://github.com/NicoHood/HID/wiki/Arduino-as-ISP) as SS pin or for additional I/O usage.
See the [16u2 pinout](https://github.com/NicoHood/HoodLoader2/wiki/Arduino-Uno-Mega-16u2-Pinout) to know where the pins are located. PB1 is equal to pin 1 and so on.

First you need a 2x2 pin header from a shop of your choice. Then solder it like this:

[4Pin Header](pictures/4Pin.jpg)