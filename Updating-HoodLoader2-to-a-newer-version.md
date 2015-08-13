####Updating to HoodLoader 2.0.5
A few major changes were made (uploading speed, BootKey) so you need to update your bootloader (v2.0.5) and software (IDE 1.6.6+) in order to use the newer features. The HID Project is now optional.

##### Moving back to factory defaults
If you ever want to reset your Arduino to its defaults you need to burn the old bootloader. You can do this with the Installation sketch or an ISP. See the normal hardware installation instruction, just select DFU + USB-Serial as bootloader.