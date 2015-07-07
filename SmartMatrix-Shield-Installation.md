Follow the instructions [[here|MicroSD Card]] to download, extract, and copy files to your microSD Card.

Connect the SmartMatrix Shield to power:

1.  Insert the power cable into the power port on the SmartMatrix Shield.
2.  Plug the power cable into a wall power outlet (the Shield does not draw power from the Micro USB cable).

The matrix panel will likely not light up or do anything, as the Aurora software did not come pre-installed on your Teensy.  Next we'll install the Aurora software.  First connect the Teensy to your computer:

1.  Insert the smaller end of a Micro USB cable into the Micro USB port on the Teensy.
2.  Insert the larger end of the Micro USB cable into one of your computer's USB ports.

Next download the required software:

1.  Download the [latest release] zip file (named "Aurora-X.x", not "Source Code").
2.  Download the [Teensy Loader Application] for your computer's operating system.
3.  Follow the instructions for running and using the Teensy Loader Application on the 'Using The Teensy Loader' page for your computer's operating system.

Finally, install the Aurora software on the Teensy:

1.  Extract the contents of the Aurora release zip file.
2.  Click the 'Open HEX File' button on the toolbar or click the File menu, then click 'Open HEX File'.
3.  Find and open the Aurora.hex file in the location to which you extracted.
4.  Press the small Reset button on the Teensy.
5.  Click the Program button on the toolbar or click the Operation menu, then click Program.
6.  Click the Reboot button on the toolbar or click the Operation menu, then click Reboot.

The Aurora software should now be running on your SmartMatrix Shield.

[latest release]:https://github.com/pixelmatix/aurora/releases/latest
[Teensy Loader Application]:https://www.pjrc.com/teensy/loader.html