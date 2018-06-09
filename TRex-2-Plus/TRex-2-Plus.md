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
Firmware Source: [https://github.com/InsanityAutomation/Marlin/tree/TM_Trex](https://github.com/InsanityAutomation/Marlin/tree/TM_Trex)

Firmware Releases
| Link | Description |
|:-----|:------------|
|[FW w/SSR](https://github.com/jim-edwards/Formbot/tree/master/T-Rex%202%2B/Firmware%20Builds/SSR_8825%20700.hex)| Official firmware with SSR Bed control |

# Custom G-Code Commands
The following table documents non-standard G-Codes present in the default firmware.  Standard codes can be found here: [https://reprap.org/wiki/G-code](https://reprap.org/wiki/G-code).

| COMMAND | Description |
| :------- |:--------|
| M605 S2 R<offset> X<delta> | Turn on Duplicate printing mode, where<offset> is the heat increase for the right extruder and <delta> is the distance between the extruders |
| M224 | LEDs OFF |
| M225 | LEDs ON |

# Useful external links
https://github.com/ManiacalLabs/3DPrinterData/tree/master/FormBot_T-Rex_2%2B

https://docs.google.com/document/d/1X9iKBzKgWQ1I8tBLrKklwFxzWS3zlSG1j6qpwIoIpjs/edit#heading=h.9kgo9bluumb9

[Facebook group: Formbot T-Rex 3D Printer](https://www.facebook.com/groups/FormbotTRex/)

[Facebook group: Formbot 3D Printer User Group](https://www.facebook.com/groups/216503422189783/)
