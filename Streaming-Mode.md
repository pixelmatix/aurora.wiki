Streaming mode allows you to send images from your PC over the Teensy's serial USB connection using any software that uses the [TPM2](https://gist.github.com/jblang/89e24e2655be6c463c56) protocol. Compatible software includes [Jinx](http://www.live-leds.de/)!, [PixelController](https://github.com/neophob/PixelController), and [Glediator](http://www.solderlab.de/index.php/software/glediator).  

For Jinx!, the graphical configuration is pretty self-explanatory, but the trick is that after you add your tpm2 serial device, you have to go to Output Patch and map all the pixels onto the device. Once you do that, choose "Start Output" from the setup window and it should start sending to the SmartMatrix.  Unfortunately, Jinx is Windows only and closed source but it really is a much nicer UI and has a lot of better effects than PixelController.

For PixelController, I used this [configuration file](https://gist.github.com/jblang/cccb8b4f7caedc689c49). 

Glediator currently has a bug where it can't output over a serial port, but it is possible to get it working following these instructions:

First, run Glediator from the command line so you can see errors.  e.g. java -jar glediator_V2.jar
You should see either errors or warnings related to RXTX

Download rxtx-2.2pre2-bins.zip from http://rxtx.qbang.org/wiki/index.php/Download

Copy RXTXcomm.jar to the Glediator/dist/lib directory replacing the existing .jar.  Copy the dll (Windows) or jnlib (Mac) to the Glediator/dist directory

Run from the commandline again.  You should get a RXTX mismatch error (this is expected, see the note on the rxtx.qbang.org download page).  If you get another error, you may have another version of rxtx somewhere else in your path (e.g. windows/system32).  Delete that so the local library is used.

The Mac version segfaults on Serial Close.  My current workaround is to unplug USB, then press Serial Close, then reconnect.

You may want to try this version if using Windows as it seems to come from a stable 2.2 release instead of prerelease.  It didn't have a Mac binary so I didn't try it myself.
http://mfizz.com/oss/rxtx-for-java

Output Options that work with Aurora: 
TPM2
Single Pixels
HL_TL
RGB
Baudrate can be 115200, or 230400 on the Mac (maybe higher on Windows)﻿
Show less