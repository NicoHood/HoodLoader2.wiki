#####Moving back to factory defaults means:
In bootloader section is the DFU bootloader again. Fuses are set to the Arduino defaults. HL2 uses different fuses to always boot into bootloader mode due to the reset mechanism.

The uploaded program/firmware is the USB-Serial firmware.

#####Restore the DFU bootloader
To restore the DFU bootloader you can use an ISP or the installation sketch.

ISP is for advanced users. Select as board 16u2 DFU and burn the DFU bootloader.
This bootloader also includes the USB-Serial firmware.
You can upload it for Uno or Mega via the Tools menu.

For the installation sketch [see this](https://github.com/NicoHood/HoodLoader2/wiki/Installation-sketch-%28standalone-Arduino-Uno-Mega%29#5-optional-switch-back-to-the-old-dfu-bootloader).