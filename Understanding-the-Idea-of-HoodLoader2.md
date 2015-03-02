###TODO

When using HoodLoader2 you have to keep one thing in mind:
You are using **two** MCUs. Have a look at this picture:

![HoodLoader2](pictures/header.jpg)

I will call them I/O MCU (328/2560) and USB MSU (16u2).
The I/O MCU is the one you always used before. You can attach shields etc.
The USB MCU is normally used for the USB-Serial communication.
Noone of the Arduino team intended to use it the way I do with HoodLoader2.

You could see it this way:
The USB MCU is an independent smaller version of the Arduino Leonardo (less ram, flash, pins etc).
And the I/O MCU is just the one you used before.

So what we are doing here is to program the USB MCU separately with custom code.
Both of them are running **independent** from each other.
If you are uploading USB stuff to the USB MCU you cannot blink the LED on pin 13 of the I/O MCU.
You have to upload the code separately and [switch to bootloader mode again.](https://github.com/NicoHood/HoodLoader2/wiki/How-to-use-reset)

With HID Project 2.2 I will provide a so called HID Bridge that does the job for you. All you have to do is to upload the receiver code to the USB MCU once and then only upload your sketch to the I/O MCU which can control the USB MCU with the normal Keyboard APIs etc. Will do some more documentation when its done...
