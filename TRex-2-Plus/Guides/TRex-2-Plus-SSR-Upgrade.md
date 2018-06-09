

```diff
- SAFETY WARNING
```

** You are working with LINE (110/220v) level circuits, depending on your country.  Please use caution as this is dangerous, follow this guide at your own risk. **

## Included Parts

  1. SSR (Solid State Relay)

  [[/TRex-2-Plus/images/TRex-2-Plus-Parts_SSR.png|SSR Image]]

  2. Thermistor and Driver

  [[/TRex-2-Plus/images/TRex-2-Plus-Parts_SSR_Driver.png|SSR Driver Image]]

## Additional Parts needed

  1. 2 conductor wire, either 12/2 or 14/2, used between Keenovo and SSR.  This is standard electrical cord, an old power cord cut up is often a good source.  Make sure the gauge / thickness of the new wire is at least as thick as the wire already there.

  2. Koptan tape
  
  3. Small zip ties

## Installation Steps

### STEP 1 - Disassemble the Keenovo

```diff
- UNPLUG EVERYTHING, YOUR HEATER AND PRINTER SHOULD NOT HAVE POWER!
```

The Keenovo controller will be used as an external display and wire block.  Pull back the rubber cover on the Keenovo heater, you will probably have to cut the ZIP ties.  It should look something like this:

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_KeenovoApart.png|Keenovo with cover removed]]

You will probably want to trim a bit of the rubber away so the new 2 conductor wire will fit through:

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_KeenovoCase.png|Keenovo with wire added]]

### STEP 2 - Wire up the Keenovo

There is a jumper wire connected between terminals 2 and terminals 3, unscrew and remove this jumper.  Be careful not to remove the other wire from terminal 3, which goes to the power output plug.  

Once the jumper wire is removed, replace it with one end of the new 2 conductor wire.  Strip the end of the 2 conductor wire casing to expose the bare copper and insert one lead into each terminal, terminal 2 and terminal 3.  The polarity of this connection does not matter.  NOTE: this will handle LINE level voltage, take special care to ensure the wire is fully inserted and no stray bits are hanging out.  Tighten down the 2 terminals.

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_KeenovoWire.png|Keenovo wire connections]]

### STEP 3 - Wire up the SSR and Driver

Strip the 2 conductor wire and connect it into the AC/Mains terminals (labeled L1 and T1) on the SSR body and screw them in tight.  The polarity does not matter.  NOTE: this will handle LINE level voltage, take special care to ensure the wire is fully inserted and no stray bits are hanging out.  It is a good idea to use crimp or solder on connectors if you have them available.  Tighten down the 2 terminals.

Connect the low current (red and black wires) from the thermistor driver to the DC side of the SSR.  These ARE polarity sensitive so make sure to connect them in the correct order.  The red/+ wire should be connected to A1 and the black/- wire should be connected to A2.

```diff
- Several users are reporting that the Red/Black wires are reversed
- (Red is Ground, Black is +5v).
```

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_DriverWire.png|Wire in SSR]]

### STEP 4 - Mount to the 3D printer

Mounting the SSR and thermistor box can be done anywhere it fits.  A convenient place to mount it is on the side next to the control board.  Note that the thermistor driver is mounted here because the mounting hole orientation makes it fit on the tower and base mounting rails.

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_DriverMount.png|Mount Location]]

### STEP 5 - Install the thermistor in the bed

Turn the printer on its side (don't forget to remove filament first!) so that you can easily get to the bottom of the heated print bed.

Once you locate the Keenovo thermistor you will need to make a small hole in the bottom of the heat pad to install the thermistor that goes to the driver. A small drill-bit works well for making the hole.
Once the hole is through the heating matt, tilt the bit at an angle and "dig" your way as far in as you can, ideally at least 2cm.  Once the hole is made, pull the drill bit out and slide the thermistor in.

Quote from the manual:
> I found a coffee straw works pretty good if you slit it down one side and cut the tip off at an angle, you can then insert it into the hole you made in the pad and slide it in with a little work. Then slide the thermistor thru the straw/tube till it gets to the end. Because of the angle cut on the tip of the straw you can now put your finger on top of the thermistor bulb, press down and pull the straw back out.  You can now remove the straw by pulling the thermistor wire out thru the slit you made down the side of the straw.

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_DrillHole.png|Drill hole]]

Make sure to route the wires so they they wont get tangled or pull tight as the bed moves!

Use some koptan tape to take the hole so the thermistor does not fall out.  Zip-tie the thermistor wire to the rest of the wires, make sure to leave proper slack for bed movment.

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_ZiptieWire.png|Ziptie Wire]]

### STEP 6 - Connect thermistor driver to controller

Take the top off the main controller, you don't have to remove it from the printer to do so.  There are 4 screws holding in on, to on the right-side top and two on the far side.  Once off, locate the 8 pin IDC connector and insert the ribbon cable from the thermistor driver.  Route the wires out the botton with the rest of the bunch.

[[/TRex-2-Plus/images/TRex-2-Plus-Instruction_DriverMainboard.png|Connect Mainboard]]

### STEP 7 - Flashing new firmware

The stock firmware needs to be updated to support the new Thermistor driver.  See the firmware section for details on flashing a proper release.

### STEP 8 - Setup for printing

Set the Keenovo controller to the highest possible temperature, the bed will only get as hot as the LOWEST of the 2 settings, the in-firmware or the Keenovo controller.

Then enable the "Bed" temperature settings in the slicer (or control it from the software)