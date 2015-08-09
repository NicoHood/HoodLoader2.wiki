In order to upload programs to a 328 or any other MCU you need to connect a few wires:

**Do not forget the capacitor or it wont work!**

![connections](pictures/Micro_Nano_bb.png)

```
Pin connections:
32u4     - 328/2560/etc
GND      - GND
5V       - 5V
TX       - RX
RX       - TX
PIN 4    - 100nF Capacitor - RESET
```

Select HL2 Uno/Mega/Nano from the boards menu. This helps you to upload programs to the I/O MCU if the custom USB MCU code is still running. It will force the USB MCU to reset and upload the program. You need to reset the USB MCU once to restart the running program if desired. Restarting the USB MCU also always resets the I/O MCU (due to a floating reset pin for a few ms).

To upload programs to the 32u4 you **need to select HoodLoader 32u4**. The Leonardo/Micro board entries wont work because of different uploading speed and BootKey position.