##### Installation sketch fails to burn bootloader
Read the installing instructions carefully, double check connections and __don't panic__!
If you have an unofficial board your ISP header (those 6 pins) might be [flipped 180 degree](https://github.com/NicoHood/HoodLoader2/wiki/Troubleshoot-FAQ#flipped-isp-header).
Also ensure to add a **100nF capacitor**, nothing less than 100nF!
![installation-sketch-fail](pictures/installation-sketch-fail.png)

##### Flipped ISP header
If you have an unofficial board your ISP header (those 6 pins) might be **flipped 180 degrees**.
Try to reconnect the wires 180 degrees flipped.
Have a closer look at the traces and ensure you don't short any wires!

![Flip180](pictures/Flip180.jpg)

##### Driver installation failed
Read the driver installation section in the readme carefully again. There is a link on how to install the drivers for Windows 8.1.
Optionally you can use the Teensy drivers as described there.

##### Does not show up as HoodLoader2 after installation
It might happen that the name doesnt change after installation. This is a problem of your OS.
Someone reported to me that he had to restart his VM with Windows 8 in order to get the correct name.
try to replug the device and restart the PC. Try to switch the USB Port as well.
You can check your version of HL2 [here](https://github.com/NicoHood/HoodLoader2/wiki/Verify-installation).

##### Found a bug?
Feel free to [open an issue on github](https://github.com/NicoHood/HoodLoader2/issues) if you have any problems
or [contact](https://nicohood.wordpress.com/about/) me for any questions!