**Caution: You will overwrite the DFU Bootloader**
You wont be able to flash any hex file with [Flip](http://www.atmel.com/tools/flip.aspx) via DFU any more.
But via avr-dude instead. You can switch back to DFU later.

Read the installing instructions carefully, double check connections and __don't panic__!**
It might be possible that you don't have a 16u2 on your Arduino board, if its a cheap clone.
It might also be possible that your ICSP header of the 16u2 is flipped 180 degrees on some unofficial boards.

**If anything goes wrong while burning the bootloader you can 'brick' your Arduino.**
In this case bricking 'only' means that you cannot use your Arduino's 16u2 USB-Serial bridge any more (and programming via USB too).
Then you need a second working Arduino to burn the bootloader again. Normally this should not happen.

**You have three options to burn the new bootloader:**
* [a) Burn it with the main MCU (328/2560) on a standalone Arduino Uno/Mega](https://github.com/NicoHood/HoodLoader2/tree/dev#a-installation-sketch-standalone-arduino-unomega)
* [b) Burn it from any other Arduino with the installation sketch](https://github.com/NicoHood/HoodLoader2/tree/dev#b-burn-the-bootloader-from-another-arduino)
* [c) Burn with an ISP (advanced users)](https://github.com/NicoHood/HoodLoader2/tree/dev#c-burning-via-isp-advanced)

### a) Installation sketch (standalone Arduino Uno/Mega)

This installation method is designed to work with a single Arduino Uno/Mega.
To install a bootloader in general you would need an ISP (In system programmer).
Most of you (me too) down own a professional ISP so we will use a trick here.

We use a modified version of Nick Gammon's [Atmega Board Programmmer](https://github.com/nickgammon/arduino_sketches).
In this case the 328/2560 acts as ISP with a the HoodLoader2.hex preloaded in PROGMEM.

##### 1. Prepare your Arduino.
First remove __all__ hardware/wires/usb-cable from your Arduino to ensure nothing is messing up the upload.
Connect all wires like in the picture below. Double check connections!

Note: It might be possible that your ICSP header of the 16u2 is flipped 180 degrees on some unofficial boards.

The 100nF Capacitor is needed to prevent the 328/2560 from not being reset.
Only plug it in __after__ the sketch is uploaded to the 16u2, you will see a note later in the instruction.

![Connections](pictures/connections.jpg)

```
100nF Capacitor:
328/2560 RESET - GND (after sketch is uploaded)

Pin connections:
328/2560 - 16u2
MOSI     - MOSI
MISO     - MISO
SCK      - SCK
PIN 10   - 16u2 RESET

Optional Buttons for recovery:
PIN 8    - Force DFU upload
PIN 7    - Force HoodLoader2 upload
```

##### 2. Upload the installation sketch
Connect your Arduino to your PC, select the Arduino Uno/Mega board like you are used to.
The installation sketch is located in *tools/Atmega_Board_Programmer/Atmega_Board_Programmer.ino*, open it with your Arduino IDE.

In the first lines of the sketch you can optionally choose to what Arduino you are uploading to otherwise it will automatically detect the correct Arduino.
**Upload the installation sketch to your Arduino Uno/Mega.** This may take a while.

![board-programmer](pictures/board-programmer.png)

##### 3. Burn the bootloader
Once the installation sketch is uploaded to your main MCU you are able to burn the bootloader to your 16u2.
To control the burning you have two options:

##### Control via Serial:
Open the Serial port monitor at baud 115200. **Now put in the 100nF capacitor.**
Follow the instructions (press 'H' + Enter) and wait. You may close the Serial monitor now.

![installation-sketch](pictures/installation-sketch.png)

##### (Optional) Control via pin 7:
**First put in the 100nF capacitor.** Press the reset button.
Connect pin 7 with ground to flash the HoodLoader2 if your serial port does not work for some reason.

Your USB device will disconnect and the 328/2560 will flash the new bootloader.

##### 4. Check bootloader installation
Now your Arduino should be flashed with the new bootloader. If its not correctly installed read the instructions carefully and try again.
To check if the installation worked fine you may check your device like that in "Devices and Printers" for Windows:

![version](pictures/version.png)

You may **remove all wires now**, they are not needed anymore once the HoodLoader2 is flashed.
Normally you don't need to do this again, maybe if there is a new HoodLoader2 version.

**Keep on reading** on how to install the board definition files and use the HoodLoader2.

##### 5. (Optional) Switch back to the old DFU bootloader
If you want to switch back to the original DFU bootloader with usbserial just do the same procedure.
Enter 'D' for DFU on the Serial monitor or short pin 8 to ground. You can use avrdude to flash .hex files so DFU is not really needed anymore.

### b) Burn the bootloader from another Arduino

You can also use a 2nd Arduino to flash the bootloader. For example if you can't access the first Arduino for some reason.
Just connect all wires from the 2nd Arduinos main MCU to the 16u2. You also need to connect 5V-5V and GND-GND to power the board.
Unplug the USB cable of the Arduino you are flashing. In this case you do not need the capacitor.

### c) Burning via ISP (advanced)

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
