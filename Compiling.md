For those familiar with Arduino development, Aurora can be compiled from source.

Arduino IDE
-----------
You'll need [Arduino](http://www.arduino.cc/en/Main/Software) 1.6.4 installed.
* Windows Installer: http://downloads.arduino.cc/arduino-1.6.4-windows.exe
* Window Zip: http://downloads.arduino.cc/arduino-1.6.4-windows.zip
* Mac OS X: http://downloads.arduino.cc/arduino-1.6.4-macosx.zip
* Linux 32 bit: http://downloads.arduino.cc/arduino-1.6.4-linux32.tar.xz
* Linux 64 bit: http://downloads.arduino.cc/arduino-1.6.4-linux64.tar.xz

Teensyduino and Libraries
--------------------------------
To compile a sketch for the Teensy 3.1, you need an add-on for the Arduino IDE called [Teensyduino](https://www.pjrc.com/teensy/td_download.html).  
Download the version 1.23 of Teensyduino for compatibility with the SmartMatrix Library.

* Windows: https://www.pjrc.com/teensy/td_123/teensyduino.exe
* Mac: https://www.pjrc.com/teensy/td_123/teensyduino.dmg
* Linux 32-bit: https://www.pjrc.com/teensy/td_123/teensyduino.32bit
* Linux 64-bit: https://www.pjrc.com/teensy/td_123/teensyduino.64bit

You will be asked to install additional libraries during the Teensyduino installation.  **Do not install all the libraries!**  

Check the boxes for these libraries:
* DS1307RTC
* IRremote
* Time

You can run the Teensyduino installer again later on if you forget to install a library or want to add a library for another sketch.

SmartMatrix Library
-------------------
The latest version of the SmartMatrix is available on the project's GitHub Releases page.  
Download the latest SmartMatrix Library ending in "32x32" (2.2 as of publishing) and install it, using [this guide](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use) as a reference if needed.
* https://github.com/pixelmatix/SmartMatrix/releases

FastLED Library
--------------- 
Install the latest version (3.1 or newer) of FastLED:
* https://github.com/FastLED/FastLED/archive/FastLED3.1.zip

Or use git to clone the FastLED repository:

1. cd ~/Documents/Arduino/libraries
2. git clone https://github.com/FastLED/FastLED.git
3. cd FastLED
4. checkout FastLED3.1

If you already have an earlier copy of FastLED installed, you will need to remove the older library before installing 3.1 or later.  
If you see any of these errors, you likely have an older version of FastLED installed:
* no known conversion for argument 4 from 'CRGB' to 'const rgb24&'
* error: 'inoise8' was not declared in this scope

First try looking for a FastLED library in your Arduino sketchbook /libraries folder and deleting it.  
If it's not there the FastLED library was probably installed by Teensyduino into your Arduino application folder.  The error includes the path of the library.  
Navigate there with Windows Explorer or OSX Finder and delete the FastLED folder.
* In OSX you will need to navigate into the the Arduino.app package to find the folder.

aJson Library
-------------
Download the zip containing the latest version from the main page, not from the releases which are out of date
* https://github.com/interactive-matter/aJson

Fix IRremote and RobotIRremote conflict
---------------------------------------
(This should be fixed in recent versions of Teensyduino) If you see a series of errors like this, containing "libraries/RobotIRremote", the RobotIRremote library that is included with the Arduino IDE by default is conflicting with the IRremote library with Teensy 3.1 support installed by Teensyduino.  
RobotIRremote needs to be removed from the Arduino Application folder
* /Applications/Arduino-test.app/Contents/Resources/Java/libraries/RobotIRremote/IRremote.cpp:87:3: error: 'TCCR2A' was not declared in this scope

The error includes the path of the library.  Navigate there with Windows Explorer or OSX Finder and delete the RobotIRremote folder.
* In OSX you will need to navigate into the the Arduino.app package to find the folder.

Aurora Sketch
-------------
Download the source code (zip) for the latest release of Aurora from Github here:
* https://github.com/pixelmatix/aurora/releases/latest

1. Extract the zip file into your Arduino Sketchbook folder.
1. Rename the folder to "Aurora" as Arduino requires the folder name to exactly match the sketch name.
1. There is an "sd" folder, which can be loaded onto a microSD card if you installed the microSD reader earlier.  The "aurora", "gifs", and "messages" folders need to be placed into the root directory of the microSD card.
1. Open the Aurora sketch in the Arduino IDE.

Compiling
---------
Under Tools, choose the settings you need for this Sketch:
* Board: Teensy 3.1
* CPU Speed: 96MHz optimized (overclock) is the only CPU Speed that will work for this application (the IRremote library does not support 72MHz)

The Sketch is ready to compile and upload.

1. Connect the Teensy 3.1 via USB to your computer
1. plug in power to the SmartMatrix Shield
1. Press Upload.

When the Arduino IDE is done compiling, it calls a second program called Teensy Loader to do the uploading. You may need to press the button on your Teensy 3.1 to start the upload.

**Done!**  You should now see a menu displayed on the LED panel, which can be controlled with the IR remote.