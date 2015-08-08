#####Updating to a newer HoodLoader2 version just works like the first install.

* Upload the installation sketch and follow the instructions again.
* Delete and redownload the software files for the board definitions (the avr/ folder).
* Reinstall the new drivers for Windows (2.0.3 and 2.0.4 only)
* Update to the newest [HID Project.](https://github.com/NicoHood/HID)
Read the updating instructions again carefully since they might have changed.

####Updating to HoodLoader 2.0.5
A few major changes were made (uploading speed, BootKey) so you need to update your bootloader and software in order to use the newer features. The HID Project will soon be optional and the u2 Series patch will hopefully be applied to the Arduino core.

##### Moving back to factory defaults
If you ever want to reset your Arduino to its defaults you need to burn the old bootloader. You can so this with the Installation sketch or an ISP. See the normal hardware installation instruction, just select DFU + USB-Serial as bootloader.