List of people interested in minicube kits:

- Ruth
- Martyn
- Matt *2
- Molly
- Alex
- (*) Fligg
- Taimur?

# Kit Contents

- 1x Driver PCB
- 1x Intrface PCB
- 1x FRDM-K64F dev kit
- 12x TLC5941PWP (HTSSOP-48)
- 20x 2k2 0805 Resistor
- 12x 100nF 0805 Capacitor
- 1x pin header
- 1x Pin sicket
- 1x 22k Resistor
- 3x 10k Resistor
- 1x 100nF Ceramic Capacitor
- 1x 2200uF Electrolytic Capacitor
- 2x Small Schottky Diode (SR104/SR150)
- 1x Large Schottky Diode (1N5822)
- 8x NX2301P Transistor (SOT-23)
- 1x DIP-16 socket
- 1x 74HC138 (or 74HCT138)
- 4x M3x12+6 Nylon Standoff
- 4x M3x6 Nylon Machine Screw
- 50m 30SWG (0.315mm) Tinned Copper Wire
- 1m 0.3mm Enamel Copper Wire
- 512x 5050 RGB LED
- 512x acrylic bead
- 1x MDF template (outline + 8 slats + 2 squares)

# Additional Tools and Materials

In addition to the above you will need the following:

- A good fine tip soldering iron
- Hot air rework gun
- Solder
- Solder paste
- Solder flux

# Instructions

## Construction time

The driver board tool a couple of hours to solder and debug.  The 8 panels took 2.5-3 hours each.  Final assembly took a few hours.

## Testing

Testing during construction is a tedious and time consuming process.  However any mistakes (e.g. dead LED or bad solder joint) are extremely hard to rectify if not caught early in the build.  I strongly recommend that full tests are performed at each stage of the build.

## Interface board

Solder transistors first and pin headers/sockets last. Pin sockets and all components go on top side of board, pin headers on underside.

The large diode may require a bit more heat than the other components to solder properly (the thick legs act as heatsinks), especially if using a very fine iron.

### Testing

Check all 8 of the anode drivers function correctly. This can be done with either a voltmeter or led+limiting resistor to ground.

## Driver Board

Solder driver chips first, then R+C, pin headers last.  Driver chips go on the top of the board, pin header on the underside.

The driver chips are quite fine pitch and have an exposed thermal pad on the bottom that needs to be soldered to the board. This makes them quite tricky to hand solder.  I found the best method was to put a small amount of solder paste on the central ground pad and in one corner. Position the chip in place and use a hot air rework gun to fix the chip to the board. Once the chip is fixed in place drag solder the rest of the legs with an iron. If a chip is in the wrong position then use the hot air rework to remove and start again. Attempting to bend pins into place is liable to break both the chip and the board pads/traces.

### Testing

It is very easy to bridge adjacent pins or fail to solder a pin. Inspect carefully with magnifier/microscope. Check all 192 cathode drivers are functioning correctly and independently. Cathode drivers can be tested with an LED connected to +5v *without* a limiting resistor (any standard LED will do). Note that adjacent driver pins do not map to adjacent led contacts.

## Matrix

The led matrix is constructed in 8x8 panels, which are then assembled onto the driver board to form the final cube.

All LEDs should be individually tested before assembly. The anode pins are indicated by the marked corner. I recommend a 22k limiting resistor off a 5v supply for this.

### Panel Construction

Place MDF template on a flat surface with the led holes at the top of the slats (furthest away from you).

Place LEDs in template with anode contacts up and lens facing away from you.

Apply small quantity of solder flux to each contact.

Cut 8 lengths of straight wire approx 150mm long

Solder 1 wire across each row of LEDs. All 3 anode contacts of each LED should be soldered to the same horizontal wire.  One end of the wire should be flush with the LED, the other left long for testing later. I found it easiest to run the wire along the side body of the LED touching the top of the contact rather than trying to balance it on the contacts.

Carefully flip the whole assembly over without letting anything fall out or move.  It may be necessary to push/wiggle the slats slightly so that they lie flat. Try to avoid twisting the LEDs when doing this. Once the cathode wires are soldered it is hard to adjust the angle of the LEDs.

Cut 24 lengths of straight wire approx 150mm long

Tin all the led cathode contacts - a small amount of solder flux may make this easier.

Solder the vertical cathode wires. Each wire should be soldered to a single contact on 8 LEDs.  The top end of the wire should be flush with the LED, the bottom end left long.  I found it easiest to solder the middle wire of each LED directly on top of the contact, and the two outer wires down the side of the contacts.

Do a full test of the panel before removing from the template.  Fixing bad joints or replacing dead LEDs is much easier while the template is still in place.  Attach a 22k limiting resistor from a 5v supply to one of the anode wires (Croc clips are handy here).  Then touch ground to each of the 24 anode wires in turn and check that the correct LED lights.  Note that if e.g. red and green are bridged then the red led will light when either cathode is touched.

Repeat this test process for each of the other 7 anodes.

Once the panel is tested the template can be removed.  Remove the outer piece first, then swing out each of the slats.

Hold the panel vertically against an MDF square.  Place a drop of superglue on the LED lens, then place an acrylic bead on top.  The bead should be oriented with the hole vertical.  A Chemical reaction between the acrylic and the glue means that the glue will remain liquid for at least a couple of minutes when placed on the led, but will set very quickly (5-10 seconds) once the bead has been placed.  This means you can place superglue on a whole row of LEDs then add the beads instead of having to do each one individually.

I used a pair of blunt nose tweezers to place the beads.  Care should be taken to avoid getting glue on the tweezers, and if this does happen then it should be cleaned off before picking up the next bead.  In addition to making the tweezers sticky, stray glue will ruin the frosted finish on the beads.

### Matrix assembly

Before mounting each panel use a straight edge to create a  sharp 90° bend 10-15mm from end of the cathode wires. This allows the wires to be located in the holes one at a time with the panel parallel to the board, then the whole panel rotated to vertical once all the wires are in place.

Note that the panels are mounted with alternating orientation.  You may need to bend the bottom section of wire at a slight angle to get even spacing between panels.

After soldering each panel to the driver board it is important to do another full test of every LED before starting the next panel.  This is the last opportunity to correct any flaws in the LED connections. Once the panel is tested the excess anode wire can be removed.

Once all panels have been attached, cut 16 straight lengths of wire approx 120mm long.  Each wire runs horizontally through all the panels just inside the outer LED.  This provides both physical and electrical connection between the panels.  A template slat can be used to ensure correct spacing. After soldering trim the excess wire.

Finally solder a length of enamel wire from the anode connectors on the interface board (P7-P14) to the anode mesh planes. P7 is the lowest/nearest plane and P14 is the top anode.

You cube should now be complete.