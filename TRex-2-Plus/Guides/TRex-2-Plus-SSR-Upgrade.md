# T-Rex 2+ Keenovo Heater upgrade to PID Control

```diff
- SAFETY WARNING
```

** You are working with LINE (110/220v) level circuits, depending on your country.  Please use caution as this is dangerous, follow this guide at your own risk. **

## Included Parts

  1. SSR (Solid State Relay)
  ![SSR Image](../TRex-2-Plus/images/TRex-2-Plus-Parts_SSR.jpg)

  2. Thermistor and Driver
  ![SSR Driver Image](../TRex-2-Plus/images/TRex-2-Plus-Parts_SSR_Driver.jpg)

## Additional Parts needed

  1. 2 conductor wire, either 12/2 or 14/2, used between Keenovo and SSR.  This is standard electrical cord, an old power cord cut up is often a good source.  Make sure the gauge / thickness of the new wire is at least as thick as the wire already there.

## Installation Steps

### STEP 1 - Disassemble the Keenovo

```diff
- UNPLUG EVERYTHING, YOUR HEATER AND PRINTER SHOULD NOT HAVE POWER!
```

The Keenovo controller will be used as an external display and wire block.  Pull back the rubber cover on the Keenovo heater, you will probably have to cut the ZIP ties.  It should look something like this:

![Keenovo with cover removed](../TRex-2-Plus/images/TRex-2-Plus-Instruction_KeenovoApart.jpg)

You will probably want to trim a bit of the rubber away so the new 2 conductor wire will fit through, something like this:

![Keenovo with wire added](../TRex-2-Plus/images/TRex-2-Plus-Instruction_KeenovoCase.jpg)

### STEP 2 - Wire up the Keenovo

There is a jumper wire connected between terminals 2 and terminals 3, unscrew and remove this jumper.  Be careful not to remove the other wire from terminal 3, which goes to the power output plug.  

Once the jumper wire is removed, replace it with one end of the new 2 conductor wire.  Strip the end of the 2 conductor wire casing to expose the bare copper and insert one lead into each terminal, terminal 2 and terminal 3.  The polarity of this connection does not matter.  NOTE: this will handle LINE level voltage, take special care to ensure the wire is fully inserted and no stray bits are hanging out.  Tighten down the 2 terminals.

![Keenovo wire connections](../TRex-2-Plus/images/TRex-2-Plus-Instruction_KeenovoWire.jpg)

### STEP 3 - Wire up the SSR and Driver

Strip the 2 conductor wire and connect it into the AC/Mains terminals (labeled L1 and T1) on the SSR body and screw them in tight.  The polarity does not matter.  NOTE: this will handle LINE level voltage, take special care to ensure the wire is fully inserted and no stray bits are hanging out.  It is a good idea to use crimp or solder on connectors if you have them available.  Tighten down the 2 terminals.

Connect the low current (red and black wires) from the thermistor driver to the DC side of the SSR.  These ARE polarity sensitive so make sure to connect them in the correct order.  The red/+ wire should be connected to A1 and the black/- wire should be connected to A2.

![Wire in SSR](../TRex-2-Plus/images/TRex-2-Plus-Instruction_DriverWire.jpg)

### STEP 4 - Mount to the 3D printer

Mounting the SSR and thermistor box can be done anywhere it fits.  A convenient place to mount it is on the side next to the control board.  Note that the thermistor driver is mounted here because the mounting hole orientation makes it fit on the tower and base mounting rails.

![Mount Location](../TRex-2-Plus/images/TRex-2-Plus-Instruction_DriverMount.jpg)

TODO: Finish the thermistor instructions

TODO: Wire into main-board

TODO: Finish firmware