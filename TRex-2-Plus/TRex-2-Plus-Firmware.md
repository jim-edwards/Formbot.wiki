# Available builds

* Official FW
    * [FW w/SSR](https://github.com/jim-edwards/Formbot/tree/master/T-Rex%202%2B/Firmware%20Builds/SSR_8825%20700.hex)

# Available sources
* Stock Source: [https://github.com/jim-edwards/Marlin/tree/formbot_trex_2plus](https://github.com/jim-edwards/Marlin/tree/formbot_trex_2plus)

* Insanity Automation Source: [https://github.com/InsanityAutomation/Marlin/tree/TM_Trex](https://github.com/InsanityAutomation/Marlin/tree/TM_Trex)

# Loading firmware
There are several ways to load firmware, the official documentation can be found here: [http://marlinfw.org/docs/basics/install_arduino.html#upload](http://marlinfw.org/docs/basics/install_arduino.html#upload).

```diff
- Uploading the firmware should also go along with a factory reset, you will loose your EEPROM settings (bed level and Z offset), don't forget to reapply them.
```

## Load using OctoPi
There is a neat plugin for octopi, found here: https://plugins.octoprint.org/plugins/firmwareupdater/.  Use avrdude set for an atmega3560 using the "wiring" programmer.

[[/TRex-2-Plus/images/TRex-2-Plus_avrdude-settings.png|AVRDude Configuration]]

# Building from source

Official documentation on building Marlin firmware from source can be found here: [http://marlinfw.org/docs/basics/install_arduino.html](http://marlinfw.org/docs/basics/install_arduino.html).

The easiest way to build the firmware is using Arduio IDE.

  1. Install Arduio IDE if not already ionstalled.

  2.  Double click on the "Marlin.ino"

  3. From the Tools->Board menu, select the "Arduino Mega/Mega 2560

  4. From Sketch->Include Libraries->Manage Libraries, install the following libs:
       * U8lib

  5. Modify the Configuration.h file to match your device, most common settings are right at the top
        * #define BedAC       - Set if you have the SSR module installed
        * #define tallVersion - Set if you have the 700mm taller unit

  6. Select Sketch->Verify/Compile
  
  7. Check the command window for the location of the output HEX file.

