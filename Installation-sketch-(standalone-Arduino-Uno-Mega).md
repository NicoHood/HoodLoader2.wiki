This installation method is designed to work with a **single Arduino Uno/Mega**.
To install a bootloader in general you would need an ISP (In system programmer).
Most of you (me too) down own a professional ISP so we will use a trick here.

We use a modified version of Nick Gammon's [Atmega Board Programmmer](https://github.com/nickgammon/arduino_sketches).
In this case the 328/2560 acts as ISP with a the HoodLoader2.hex preloaded in PROGMEM.

#### 1. Prepare your Arduino
First remove __all__ hardware/wires/usb-cable from your Arduino to ensure nothing is messing up the upload.
Never change wires when the devices are powered! 

#### 2. Upload the installation sketch
1. Connect your Arduino to your PC
2. Select the Arduino Uno/Mega board like you are used to (do not select 16u2).
3. Open the installation sketch [`Installation_Sketch.ino`](https://github.com/NicoHood/HoodLoader2/blob/master/Installation_Sketch/Installation_Sketch.ino)
4. Edit the Settings if needed (for Uno, Mega, 8u2 or 32u2 board for example).
5. Upload the installation sketch to your Arduino Uno/Mega (Ctrl + U).
6. Wait until it says "Done uploading". This may take a while.
7. **Disconnect the Arduino from USB**

*Sketch might look different in newer versions*
![board-programmer](pictures/board-programmer.png)

#### 3. Wire up your Arduino

Connect all wires like in the picture below when the Arduino is **plugged off*.
Double check connections!

Note: It might be possible that your ICSP header of the 16u2 is [flipped 180 degrees](https://github.com/NicoHood/HoodLoader2/wiki/Troubleshoot-FAQ#flipped-isp-header) on some unofficial boards.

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



#### 3. Burn the bootloader
Once the installation sketch is uploaded to your main MCU you are able to burn the bootloader to your 16u2.
To control the burning you have two options:

##### Control via Serial:
1. Open the Serial port monitor at baud 115200. 
2. Put in the 100nF capacitor.
3. Follow the instructions (press 'U' or 'M' + Enter) and wait.
4. Your USB device will disconnect and the 328/2560 will flash the new bootloader.
5. Wait until the Led blinks.
6. You may close the Serial monitor now.

For more help have a look [here](https://github.com/NicoHood/HoodLoader2/wiki/Troubleshoot-FAQ).

![installation-sketch](pictures/installation-sketch.png)

##### (Optional) Control via pin 7:
You can use this option to flash the HoodLoader2 if your serial port does not work for some reason.

1. Put in the 100nF capacitor.
2. Press the reset button.
3. Connect pin 7 with ground.
4. Your USB device will disconnect and the 328/2560 will flash the new bootloader.
5. Wait until the Led blinks.

If the Led blinks slow (every second) the installation failed.
For more help have a look [here](https://github.com/NicoHood/HoodLoader2/wiki/Troubleshoot-FAQ).

#### 4. Check bootloader installation
Now your Arduino should be flashed with the new bootloader if the Led blinks fast (every 100ms).
To check your HoodLoader2 installation version [read on here](https://github.com/NicoHood/HoodLoader2/wiki/Verify-installation).
If its not correctly installed read the instructions carefully and try again.
But if everything is okay you may remove the wires now (plug it out first to not destroy anything).

#### 5. (Optional) Switch back to the old DFU bootloader
You can use avrdude to flash .hex files so DFU is not really needed anymore.
If you want to switch back to the original DFU bootloader with Usb-Serial anyways just do the same procedure.
Enter 'D' for DFU on the Serial monitor or short pin 8 to ground.

By default this will only install the DFU bootloader, not the USB-Serial Firmware.
If you also want to install the USB-Serial Firmware with DFU at once you should change some default settings.
Set FORCE_MEGA_BOOTLOADER to true if you want to flash the DFU bootloader for an Arduino Mega.

```cpp
// make some of these false to reduce compile size (the ones you don't want)
#define USE_ATMEGA8U2 false
#define USE_ATMEGA16U2 true
#define USE_ATMEGA32U2 false
#define USE_AT90USB162 false // todo, not supported

// also use Mega 16u2 bootloader files?
#define USE_MEGA_BOOTLOADER false

// force Mega bootloader for blind pin selection/DFU hex file
#define FORCE_MEGA_BOOTLOADER false

// DFU options (16u2 only)
#ifdef USE_ATMEGA16U2
#define USE_ATMEGA16U2_DFU true
// use the full 16kb DFU Bootloader with USB-Serial
// you have to deactuivate the mega bootloader then
// but you can stull burn a mega DFU file in the followed setting
#define USE_ATMEGA16U2_DFU_FULL true
#endif
```