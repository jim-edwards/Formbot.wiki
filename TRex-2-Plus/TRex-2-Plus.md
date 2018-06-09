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
  [[SSR Upgrade - Install Guide|TRex-2-Plus-SSR-Upgrade]]

# Advanced Guides
Nothing yet

# Slicer profiles
   [CURA](https://github.com/jim-edwards/Formbot/tree/master/T-Rex%202%2B/Slicer%20Profiles/CURA)

   [Simplify 3D](https://github.com/jim-edwards/Formbot/tree/master/T-Rex%202%2B/Slicer%20Profiles/Simplify3D)

# Printable parts
Nothing yet

# Firmware
  [[Firmware Building/Loading|TRex-2-Plus-Firmware]]

# Custom G-Code Commands
The following table documents non-standard G-Codes present in the stock firmware.  Standard codes can be found here: [https://reprap.org/wiki/G-code](https://reprap.org/wiki/G-code).

| COMMAND | Description |
| :------- |:--------|
| M224 | LEDs OFF (modern firmware uses standard M355 S0) |
| M225 | LEDs ON (modern firmware uses standard M355 S1) |
| M3 | Laser ON (matches standard firmware for FAN_AS_LASER) |
| M5 | Laser OFF (matches standard firmware for FAN_AS_LASER) |

# Useful external links
https://github.com/ManiacalLabs/3DPrinterData/tree/master/FormBot_T-Rex_2%2B

https://docs.google.com/document/d/1X9iKBzKgWQ1I8tBLrKklwFxzWS3zlSG1j6qpwIoIpjs/edit#heading=h.9kgo9bluumb9

[Facebook group: Formbot T-Rex 3D Printer](https://www.facebook.com/groups/FormbotTRex/)

[Facebook group: Formbot 3D Printer User Group](https://www.facebook.com/groups/216503422189783/)
