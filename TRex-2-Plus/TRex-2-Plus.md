# Product Overview

Manufacture URL: [Formbot T-Rex 2+](http://www.formbot3d.com/formbot-large-format-multifunction-3d-printer-t-rex-2-with-400x400x500mm-build-size_p0018.html)

![Product Image](TRex-2-Plus/TRex-2-Plus-product.png)

## Top Features:
    * Independent Dual Extruder(IDEX)
    * Industrial Linear Guide
    * TBI Ball Screw
    * Quick-replaceable Hotend
    * UBL Auto Bed Leveling
    * Extruder Wiping System
    * Customized Print Bed
    * 400x400x500mm or 400x400x700mm Build Size
    * Dual Zone Heating Plate (Optional)
    * High-temp. Extruder (Optional)
    * Laser Engraver (Optional)

## Main-board details
  * Stock Firmware: Marlin
  * CPU: ATmega2560
  * Board: Custom, based on [MKS GEN](https://reprap.org/wiki/MKS_GEN)

# Recommended Print temperatures
| Plastic  |Extruder | Bed     |
| :------- |--------:| -------:|
| PLA      |190-200C |50-60C   |
| ABS      |220-230C |100-110C |

# Standard Guides
  [[Install Guide: SSR Upgrade|TRex-2-Plus-SSR-Upgrade]]

  [Manual: Installation](https://github.com/jim-edwards/Formbot/tree/master/T-Rex%202%2B/Official_SD/3D%20Printing)

  [Manual: Keenovo Controller](https://github.com/jim-edwards/Formbot/blob/master/T-Rex%202%2B/Official_SD/Manual%20of%20Dual%20Zone%20Heating%20Pad.pdf)


# Advanced Guides
Nothing yet

# Slicer profiles
   [CURA](https://github.com/jim-edwards/Formbot/tree/master/T-Rex%202%2B/Slicer%20Profiles/CURA)

   [Simplify 3D](https://github.com/jim-edwards/Formbot/tree/master/T-Rex%202%2B/Slicer%20Profiles/Simplify3D)

# Printable parts
   * Stock replacement parts

   * Modified replacement parts
       * [Motor mount/tensioner](https://www.thingiverse.com/thing:2790968)
       * [80mm Fan control cover](https://www.thingiverse.com/thing:2663508)
       * [Drip bucket](https://www.thingiverse.com/thing:2663490)

   * Keenovo controller mounts
       * [4040 Side mount](https://www.thingiverse.com/thing:2761337)
       * [Replacement case](https://www.thingiverse.com/thing:1752216)

   * Spool holders
       * [Wire Guide](https://www.thingiverse.com/thing:2746793)
       * [Side Spool Holder](https://www.thingiverse.com/thing:2416084)
       * [Rod Spool Holder](https://www.thingiverse.com/thing:2596756)
       * [Roller Spool Holder](https://www.thingiverse.com/thing:2863677)

   * Heated bed
       * [Holders](https://www.thingiverse.com/thing:2259638)
       * [Cable Tray](https://www.thingiverse.com/thing:2596535)

   * Print heads
       * [E3Dv6 Mount](https://www.thingiverse.com/thing:2345578)
       * [Cooling Nozzle](https://www.thingiverse.com/thing:2799947)
       * [Bowden Adapter](https://www.thingiverse.com/thing:2526360)
   
   * Misc
       * [Tool holder](https://www.thingiverse.com/thing:2810392)
       * [Dial caliper mount](https://www.thingiverse.com/thing:2820024)

# Firmware
  [[Firmware Building/Loading|TRex-2-Plus-Firmware]]

# Custom G-Code Commands
The following table documents non-standard G-Codes present in the stock firmware.  Standard codes can be found here: [https://reprap.org/wiki/G-code](https://reprap.org/wiki/G-code).

| COMMAND | Description |
| :------- |:--------|
| M224 | LEDs OFF (CONFLICT WARNING! modern/standard firmware uses standard M355 S0) |
| M225 | LEDs ON (CONFLICT WARNING! modern/standard firmware uses standard M355 S1) |
| M3 | Laser ON (matches standard firmware for FAN_AS_LASER) |
| M5 | Laser OFF (matches standard firmware for FAN_AS_LASER) |

# Useful external links
https://github.com/ManiacalLabs/3DPrinterData/tree/master/FormBot_T-Rex_2%2B

https://docs.google.com/document/d/1X9iKBzKgWQ1I8tBLrKklwFxzWS3zlSG1j6qpwIoIpjs/edit#heading=h.9kgo9bluumb9

[Facebook group: Formbot T-Rex 3D Printer](https://www.facebook.com/groups/FormbotTRex/)

[Facebook group: Formbot 3D Printer User Group](https://www.facebook.com/groups/216503422189783/)
