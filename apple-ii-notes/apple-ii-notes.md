# Building the keyboard

This document walks through the keyboard assembly process for the classic keyboard in Apple II configuration, using Cherry MX keys.

<details>
<summary>**Gather the parts**</summary>

If you got the kit from ReActiveMicro, then your kit will include:

- A Keyboard PCB
- an aligner PCB
- an encoder PCB
- a bag of components and connectors
- a bag of #4 hardware to mount the aligner and encoder to the PCB
- a bag of #6 hardware to mount the keyboard to an Apple II case.
- a bag of Gateron Black key switches
- a bag of custom keycaps

  [[images/parts.jpg]]

</details>


## Building the Keyboard
<details>
<summary>Prepare the keyboard PCB</summary>

A few parts must be added to the PCB before attaching the aligner, because these
parts will be difficult or impossible to add once the keyboard is assembled.  Note: the keyboard is designed to accommodate SMT diodes and resistors.  If you got your kit from me or from ReActiveMicro, the SMT components are already installed:

[[images/smt_installed.jpg]]

1. Solder the 40-pin header to the back side of the PCB. The connector should be
   opposite the silk-screen side, as illustrated. The connector will be on the
   same size as the surface mount resistor as shown in the photos, and the pins
   will be soldered on the oppsosite side (the front side). Ignore the screws
   adjacent to the connector in the second photo. They are installed later.

   [[images/connector-female.jpg]]
   
   [[images/aligner-assembly-sandwich.jpg]]


1. Install the spacebar stabilizer hardware on the PCB. Make sure the metal
   stabilizer rod is properly installed. Both of the stabilizers should move
   freely, and should move together. (If you have the ReActiveMicro kit, the
   stabilizer hardware is included with the spacebar in the keycap set.)

   [[images/spacebar-stabilizer-hardware-unpacked.jpg]]

   [[images/spacebar-stabilizer-hardware-installed.jpg]]

1. Install the two encoder standoffs as shown: The nuts will be on the front of
   the keyboard (the silk screen side).  No locknuts are necessary here.

   [[images/encoder-standoffs-back.jpg]]

   [[images/encoder-standoffs-front.jpg]]

</details>

<details>
<summary>Assemble the keyboard+aligner frame</summary>

The keyboard aligner not only ensures that the keys are properly aligned--it
also forms a torsion box with the PCB to add stiffness to the completed
assembly. Be sure not to leave out the lockwashers, as they help to stabilize
the torsion-box structure, along with the soldered-in keyswitches.
  
[[images/aligner-assembly-hardware.jpg]]

1. Install the 7/16 machine screws, with a lockwasher for each screw, in the
   aligner. There will be five screws along the top and four along the bottom of
   the aligner, as shown. Once installed, secure the screws using masking tape
   or painters tape.

   [[images/aligner-assembly-screws.jpg]]

2. Secure the screws to the aligner with painters tape or masking tape. Then,
   turn over the aligner, and slip a 1/8" plastic spacer over each screw.

   [[images/aligner-assembly-spacers.jpg]]

3. Fit the upside-down PCB over the screws to complete the aligner-spacer-PCB sandwich.

   [[images/aligner-assembly-sandwich.jpg]]

4. Secure the screws by installing lockwashers and hex nuts on the back of the
   PCB. Tighten the hex nuts with sufficient torque to flatten and fully engage
   the lockwashers.

   [[images/aligner-assembly-complete.jpg]]

   [[images/aligner-assembly-complete-front.jpg]]
</details>

<details>
<summary>Install the switches</summary>

1. The Apple II layout has 53 keys.  The classic keyboard can accommodate a larger layout and therefore has more keys than used by the Apple II configuration.  If you need the Apple II layout in order to mount the keyboard in an Apple II case, then you will want to avoid placing keys outside the Apple II layout (and then having to desolder them).  Therefore, I suggest first installing "boundary" keys for each row.  Populate the following:
- The second key in the top row.
- The first key in each of the second, third, and fourth rows
- The third-to-last key in each row (the last two keys in each row will be unpopulated)

  [[images/keys-boundaries.jpg]]

2. Install the rest of the keys, filling in the rows between the "boundary" keys.

Notes:
- I like to solder the switches in one row at a time.  That way, it's harder to miss a lead than if all the switches are installed before soldering.
- The switch leads are thin and fragile.  Make sure the leads are straight before installing each switch.
- Before soldering a row of switches inspect the PCB visually and by feel to make sure both leads made it through the PCB for each switch.  If one key is bent (like the pic below) then you will have an opportunity to straighten it out.

[[images/keys-bent-pin.jpg]]

</details>

<details>
<summary>Install the LED</summary>

Install the LED on the POWER switch. There is a slot along the bottom of the switch that provides access to the LED pads on the PCB.  The long lead is the anode (the + side), and should be on the LEFT side as you face the keyboard.  

[[images/led-orientation.jpg]]

[[images/led-installed.jpg]]

An amber LED is included in the components kit, but feel free to choose any color you prefer.

If you plan on populating the full classic layout, you may also want to install an LED at the position marked "caps lock" on the PCB

</details>

<details>
<summary>Install the keycaps</summary>

As you can see, the classic keycap set includes additional keycaps beyond the Apple 2 keycap set, in case you should choose to populate the full classic layout.  There are a few keycaps beyond the standard classic layout, to permit some flexibility in the layout, according to taste.  Note that if you alter the layout, you may wish to make some changes to the keymaps in the firmware.

</details>

## Building the Encoder

<details>

<summary>Install the SMT crystal (optional)</summary>

You may optionally install a 16 MHz crystal. By default the microcontroller uses
the internal 8 MHz clock, even if you do install the 16 MHz crystal. If you wish
to enable the crystal, you will have to set the appropriate fuses, and you also
may wish to adjust the firmware key-repeat rate. The current firmware runs just
fine without the crystal.

[[images/encoder-crystal.jpg]]

</details>

<details>
<summary>Install the parallel out connector</summary>

The parallel out connector interfaces with the host computer.  If you plan to use the keyboard with an Apple 1, Mimeo 1, or similar clone, then install the 16-pin socket in the Apple 1 location.  If you plan to use the keyboard with an Apple II/II+ or a Replica 1, then use the Apple 2 connector.  Of course, you can install sockets in both connectors if you want to use the keyboard with either type of machine.

**Note:** For the computer interface, I recomment using a dual-wipe socket, and ***not** a machine-pin socket.  Machine-pin sockets grip the pins more tightly and are more likely to bend pins on the ribbon cable as you remove and re-insert the cable connectors.

</details>

<details>
<summary>install the programming, output, and config headers</summary>

1. Install the 6-pin right-angle ICSP (In circuit serial programming) header in the space labeled "ISP" on header J6.  If you plan to use JTAG for debugging or programming, then you can use a 14-pin header to cover the entire J6 footprint.

1. Install the 5-pin control/output header at J4.

1. Install the 16-pin configuration header at SW1.  If you desire, you can install a DIP switch at SW1 instead.  The DIP switch is a tidy option.  However, I have gravitated toward the header because DIP switches have different numbering from the PCB silk-screen, which can be confusing, and it's sometimes hard to tell which position is open and which is closed.  Also, many DIP switches are hard to access without removing the encoder from the keyboard.  Headers and jumpers are unambiguous, and easy to manipulate with the encoder mounted to the keyboard.

[[images/encoder-misc-connectors.jpg]]

</details>

<details>
<summary>install the 40-pin keyboard header</summary>

Next install the 40-pin male keyboard header as shown.  The two resistor arrays shown are discussed further down.

[[images/encoder-kbd-connector.jpg]]

</details>

<details>
<summary>Configure the options header for the Apple II keymap</summary>

Place jumpers at positions 0, 1, and 7.  This does the following:

- Positions 0-3 are the keymap ID. Positions 0 and 1 configure for keymap 3, the
  Apple II ALL-CAPS configuration. See the "tweaks" section if you are
  interested in an lowercase/uppercase keymap.

- Position 7 sets positive or negative strobe. The Apple 1 and Apple 2 use a
  positive strobe. However, the negative strobe works as well. The strobe is
  triggered on the rising (trailing) edge of the negative strobe, instead of the
  falling (leading) edge.
-   
[[images/encoder-basic-apple-settings.jpg]]

</details>

<details>
<summary>Mount the encoder to the keyboard</summary>

Mate the 40-pin connectors and install the two 1/4" #4-40 screws:

[[images/encoder-mounted.jpg]]

</details>



<details>
<summary></summary>

</details>

<details>
<summary></summary>

</details>




If you want Upper and Lower case, then you
  can remove the jumper at position 1 to select keymap 2. However, be aware that
  some keys will behave differently. For example, the POWER key becomes a CAPS
  LOCK, and the N-^ and P-@ keys will behavee as regular upper/lower keys. The
  Upper lower keymap is a work in progress, and I accept any suggestions.
  
Mount the keyboard to the case using 6-32 Male/Femail standoffs.  This will keep the keys from protruding too much, and provides room for the lid to slide between the case and the keyboard.

Because the threads for the keyboard screws are angled relative to the case, I suggest using an internal-tooth lockwasher between the standoffs and the case to provide a bit of traction.

I also suggest using thin insulating plastic washers beneath the screw heads to protect the PCB, although this is optional.



<details>
<summary>Mounting keyboards with Cherry MX keys</summary>

Parts:

* (qty 4) standoff, 6-32, 3/16".  Example: https://www.mcmaster.com/93505A633
* (qty 4) internal tooth lock washers, #6.  Example: https://www.mcmaster.com/91108A140
* (qty 4) plastic washers, #6 (optional).  Example: https://www.mcmaster.com/90295A380

</details>


</details>

<details>
<summary>Mounting keyboards with Futaba MD4-PCS keys</summary>
Parts:

* (qty 4) standoff, 6-32, 5/8".  Example: https://www.mcmaster.com/93505A443
* (qty 4) internal tooth lock washers, #6.  Example: https://www.mcmaster.com/91108A140
* (qty 4) plastic washers, #6 (optional).  Example: https://www.mcmaster.com/90295A380
</details>
