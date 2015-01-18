
### How to use the reset

![Bootloader Modes](pictures/bootloader.png)

**Short the reset pin once to enter/restart the actual 16u2 program**. Your 16u2 firmware/sketch starts running.
By default the program starts when you plug in the USB-Cable. If no program is presented the bootloader will run.

**Short the reset pin twice to enter bootloader mode manually** to upload code to the 16u2 or the 328/2560.
Then you have full CDC bootloader functions and USB-Serial with auto reset (like on a not modified Arduino except baud 57600).

Once you've uploaded your custom program it is possible that you don't have the CDC Serial any more.
That might happen if you want to use more USB-HID functions instead of a CDC Serial.
To flash the two MCUs (16u2 and 328/2560) you need to enter bootloader mode again by shorting the reset pin twice.

**In bootloader mode the device may enumerate as different USB device than the uploaded sketch.
The HoodLoader2 itself just needs the standard Arduino drivers.**

![16u2 Reset](pictures/reset.jpg)

### Uploading programs

**To actually use the new HoodLoader2 you have a few options**
* a) [Upload sketches to the 328/2560 via Arduino IDE](https://github.com/NicoHood/HoodLoader2/tree/dev#how-to-upload-sketches-to-the-3282560)
* b) [Upload sketches to the 16u2 via Arduino IDE](https://github.com/NicoHood/HoodLoader2/tree/dev#how-to-upload-sketches-to-the-16u2-via-ide)
* c) [Upload firmwares(.hex files) to the 16u2 via Avrdude](https://github.com/NicoHood/HoodLoader2/tree/dev#how-to-flasherase-firmwares-hex-files-with-avrdude)

### a) How to upload sketches to the 328/2560

Short the 16u2's reset pin twice to enter bootloader mode. You can upload your Arduino sketch like you are used to.
You might need to check the correct Serial port in the IDE though. To start the 16u2 sketch again short reset once.
To get Serial Debug output from the 328/2560 you also have to enter bootloader mode again.


### b) How to upload sketches to the 16u2 via IDE

You can now use the 16u2 as normal Arduino USB board like a Leonardo/Micro/Teensy.
Therefore you need the HID-Project which you should have installed above.
[Read the how to use section for HoodLoader2 of the HID Project.](https://github.com/NicoHood/HID/tree/Official-Integration#microleonardo--hoodloader2)

Have a look at the examples in the HID Project and check out the [pinout](https://github.com/NicoHood/HoodLoader2#arduino-unomega-16u2-pinout) below.
**Keep in mind that the Leds have inverted logic. Writing LOW means turn them on.**
Once you've uploaded your first HoodLoader2 sketch it should switch to a different Serial comport and show up as HoodLoader2 16u2:

![hoodloader2device](pictures/hoodloader2device.png)

##### Deactivating USB-Core
If you don't want to use the USB-Core you can also choose under *Tools/USB Core* "No USB functions" to get rid of the USB stuff
and save the ram for other stuff if you don't need it. You also don't need the HID Project essentially if you don't want to use the USB functions.

**The workaround is no longer needed with version 2.0.1 or newer.**

### c) How to flash/erase firmwares (.hex files) with avrdude

If you want to upload a self compiled firmware(.hex file) from for example a LUFA project like the
[HoodLoader1](https://github.com/NicoHood/HoodLoader) you wont be able to use DFU via Flip any more. But you can use avrdude instead:

A copy of avrdude for windows is already included in *tools/avrdude/*. The libusb0.dll was taken from an Arduino IDE installation.
You can download the newest avrdude [here](http://download.savannah.gnu.org/releases/avrdude/).

Open a cmd or terminal and try the following code. You can also use the provided *tools/flash.bat* file (windows only) for easier uploading.

```bash
#select com port, device and .hex file yourself
avrdude.exe -C avrdude.conf -p atmega16u2 -c avr109 -b 57600 -P COM1 -U flash:w:HoodLoader1_8.hex

avrdude.exe -C avrdude.conf -p atmega16u2 -c avr109 -b 57600 -P COM1 -e
```

This can also be used to erase the program from your 16u2 if you always want to use it as normal USB-Serial bridge again (always stay in bootloader mode).
And yes, it's correct that **you can have HoodLoader2 and HoodLoader1 running 'at the same time'** since v2 is a real bootloader and v1 'only' a firmware.
