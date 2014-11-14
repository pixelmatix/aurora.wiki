Draft - Needs formatting

	* Arduino IDE
		* You'll need Arduino 1.0.5 or 1.0.6 (not 1.5.x) installed.
		* http://arduino.cc/en/main/software
	* Teensyduino and IRremote Library
		* To compile a sketch for the Teensy 3.1, you need an add-on for the Arduino IDE called Teensyduino.  Download the latest version of Teensyduino (1.20 as of publishing) for compatibility with the SmartMatrix Library.
		* http://www.pjrc.com/teensy/td_download.html
		* You will be asked to install additional libraries during the Teensyduino installation.  **Do not install all the libraries!**
		* The latest version of Teensyduino includes FastLED version 2.0 which is too old to work with SmartMatrix, so make sure the FastLED library box is unchecked.  
		* Check the boxes for these libraries:
			* DS1307RTC
			* IRremote
			* Time
		* You can run the Teensyduino installer again later on if you forget to install a library or want to add a library for another sketch.
	* SmartMatrix Library
		* The latest version of the SmartMatrix is available on the project's GitHub Releases page.  Download the latest SmartMatrix Library ending in "32x32" (2.1 as of publishing) and install it, using [this guide](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use) as a reference if needed.
		* https://github.com/pixelmatix/SmartMatrix/releases
	* FastLED Library
		* FastLED releases starting with 3.0 have support for the SmartMatrix Library.  Install the latest version of FastLED from the releases page:
		* https://github.com/FastLED/FastLED/releases
		* If you already have an earlier copy of FastLED installed, you will need to remove the older library before installing 3.0 or later.  If you see any of these errors, you likely have an older version of FastLED installed:
			* no known conversion for argument 4 from 'CRGB' to 'const rgb24&'
			* error: 'inoise8' was not declared in this scope
		* First try looking for a FastLED library in your Arduino sketchbook /libraries folder and deleting it.  If it's not there the FastLED library was probably installed by Teensyduino into your Arduino application folder.  The error includes the path of the library.  Navigate there with Windows Explorer or OSX Finder and delete the FastLED folder.  In OSX you will need to navigate into the the Arduino.app package to find the folder.
	* aJson Library
		* Download the zip containing the latest version from the main page, not from the releases which are out of date
		* https://github.com/interactive-matter/aJson
	* Fix IRremote and RobotIRremote conflict
		* If you see a series of errors like this, containing "libraries/RobotIRremote", the RobotIRremote library that is included with the Arduino IDE by default is conflicting with the IRremote library with Teensy 3.1 support installed by Teensyduino.  RobotIRremote needs to be removed from the Arduino Application folder
		* /Applications/Arduino-test.app/Contents/Resources/Java/libraries/RobotIRremote/IRremote.cpp:87:3: error: 'TCCR2A' was not declared in this scope
		* The error includes the path of the library.  Navigate there with Windows Explorer or OSX Finder and delete the RobotIRremote folder.  In OSX you will need to navigate into the the Arduino.app package to find the folder.
	* Aurora Sketch
		* Download the source code (zip) for the latest release of Aurora from Github here:
			* https://github.com/pixelmatix/aurora/releases
			* Extract the zip file into your Arduino Sketchbook folder.  Rename the folder to "Aurora" as Arduino requires the folder name to exactly match the sketch name.
			* There is an "sd" folder, which can be loaded onto a microSD card if you installed the microSD reader earlier.  The "aurora", "gifs", and "messages" folders need to be placed into the root directory of the microSD card.
			* Open the Aurora sketch in the Arduino IDE.
	* Compiling
		* Under Tools, choose the settings you need for this Sketch:
			* Board: Teensy 3.1
			* CPU Speed: 48MHz or 96MHz (overclock) are the only CPU Speeds that will work for this application (the IRremote library does not support 72MHz)
			* ![title](Notes/images/Teensy-settings-screenshot.png)
		* The Sketch is ready to compile and upload.  Connect the Teensy 3.1 via USB to your computer, plug in power to the SmartMatrix Shield, and press Upload.  When the Arduino IDE is done compiling, it calls a second program called Teensy Loader to do the uploading. You may need to press the button on your Teensy 3.1 to start the upload.
		* You should now see a menu displayed on the LED panel, which can be controlled with the IR remote.




For those familiar with Arduino development, Aurora can easily be compiled from source.

Required software:

* [Teensyduino Software]
* [Arduino Software] *(currently requires version 1.0.6)*

Source code and libraries:

* [Aurora Source Code]
* [SmartMatrix Library]
* [FastLED Library] **(make sure you pull the latest changes (v3.0 release) from master!)**
* [IR Remote Library]
* [SD Library]
* [Time Library]
* [DS1307RTC Library]

After downloading and installing all of the software, download all of the required libraries and extract/place them in your Arduino libraries directory on your computer.  For more information, see [Installing Additional Arduino Libraries]

Next, connect your Aurora display. See installation instructions above for more information.

Finally, open Aurora.ino in the Arduino IDE and click the Upload button.

[Teensyduino Software]:https://www.pjrc.com/teensy/td_download.html
[Arduino Software]:http://www.arduino.cc/en/Main/Software
[Installing Additional Arduino Libraries]:http://arduino.cc/en/Guide/Libraries
[Aurora Source Code]:https://github.com/pixelmatix/aurora
[SmartMatrix Library]:https://github.com/pixelmatix/SmartMatrix
[FastLED Library]:https://github.com/FastLED/FastLED
[IR Remote Library]:https://github.com/shirriff/Arduino-IRremote
[SD Library]:https://github.com/adafruit/sd
[Time Library]:https://github.com/PaulStoffregen/Time
[DS1307RTC Library]:https://www.pjrc.com/teensy/td_libs_DS1307RTC.html