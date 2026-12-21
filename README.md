# Desktop LED Neon Sign with Dimmer, USB or AA Power

![Photo of the finished desktop neon sign: a glowing cactus outline on its round printed base](images/cover.jpg)

Glowing desktop signs you print and wire yourself. Silicone neon-effect LED strip sits in a printed outline (cactus, pineapple or planet), and the round base holds a small dimmer board, four AA batteries and a micro-USB socket. Flip the toggle one way for batteries, the other way for USB, centre for off, and turn the knob to dim it.

Remix of [Make Your Own Customisable Desktop LED Neon Signs / Lights](https://www.instructables.com/Make-Your-Own-Customisable-Desktop-LED-Neon-Signs-/) by DIY Machines, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

There is no code: the dimmer is an analog 555 circuit. Order the dimmer board from the designer's PCBWay project page (link in "What you need" below); its component list is in `source/upstream/pcbway/`. The 14 print files (7 parts, each as STL and 3MF) are in `print-files/`. The original files are in `source/upstream/`: the STL and 3MF files in `files/`, the author's step photos in `images/` and the board's component list in `pcbway/`.

A small glowing sign for your desk or shelf. Silicone neon-effect LED strip is pressed into a printed outline (a
cactus, a pineapple or a planet). The round base holds a little dimmer board, four AA batteries and a micro-USB socket.
A three-position toggle selects batteries, off or USB, and the knob dims the light.

There is no microcontroller and no code: the dimmer is a 555 timer that switches the LEDs on and off very fast through
a MOSFET, and the knob sets how long they stay on. Plan a day or two, most of it printing. You need a 3D printer with
a bed of at least 235 mm in one direction for the shapes (the cactus is 231 mm wide), and basic through-hole soldering.

### What you need

- The printed parts (section 2), in any rigid filament (PLA, PETG or ABS).
- The dimmer board: order it from the designer's PCBWay project page,
  https://www.pcbway.com/project/shareproject/Desktop_Neon_Effect_LED_Signs_9ae14310.html (use the order button on
  that page). If you would rather not order a board, the original article (step 3) has a wiring diagram for building
  the same circuit on perforated board.
- Everything in the Bill of Material: 5 V neon strip 6 x 12 mm in one or two colors, an NE555 timer and its DIP-8
  socket, an IRLB8721PBF MOSFET, two 1 kohm resistors, two 0.1 uF electrolytic capacitors, two 1N4148 diodes, a B50K
  potentiometer (16 mm, 3 pins), a mini DPDT ON-OFF-ON toggle switch (6 pins), a micro-USB socket, four single AA
  battery holders with PCB pins, a micro-USB cable, 22 AWG wire and six M3 x 8 mm socket head screws.
- Four AA batteries if you want to run it without a cable.
- Tools: soldering iron, flush cutters, wire stripper, helping hands and a 2.5 mm hex key.

### 1. Print the parts

0.2 mm layers, 3 walls, 15-20 % infill, no supports and no brim. Each part comes as STL and as 3MF; use either.

| File | Print | Notes |
|---|---|---|
| Desktop Neon - Shape - Cactus.stl | 1 | Pick one shape. 231 mm wide, 13.5 mm thick. |
| Desktop Neon - Shape - Pineapple.stl | 1 | Alternative shape, 226 mm wide |
| Desktop Neon - Shape - Planet.stl | 1 | Alternative shape, 207 mm wide |
| Desktop Neon - Housing Bottom.stl | 1 | Round base, 109 mm across |
| Desktop Neon - Housing Top.stl | 1 | Lid of the base with the switch and grid openings |
| Desktop Neon - Dial.stl | 1 | Knob for the potentiometer |
| Desktop Neon - Toggle.stl | 1 | Cap for the toggle switch lever |

A glow-in-the-dark or a bright filament for the shape gives a nice effect even when the LEDs are off.

### 2. Cut the neon strip

1. Lay the strip into the channel of the printed shape to see how long each piece has to be. For two colors, decide
   where the color changes (for example where the pineapple's leaves start).
2. Cut only through the middle of the dark marks that you can see through the side of the strip: they are the copper
   pads between sections. A cut anywhere else leaves a dark section.

### 3. Wire the strip pieces

1. Take the pieces out of the shape again.
2. At one end of each piece, cut away a little of the silicone with the flush cutters to expose the two copper pads.
3. For each piece, cut a red and a black wire long enough to run from that end of the strip, round the shape to its
   base, and then at least 12 cm further. Tin the wire ends and the pads.
4. Solder red to the pad furthest from the front (light-emitting) face of the strip, which is +, and black to the
   other pad, which is -. Keep to these colors; it makes the board connections simple.
5. Press the pieces back into the shape, routing the wires under the pieces so they do not show from the front.

### 4. Assemble the base and the shape

1. Put the housing top on the housing bottom.
2. Set the shape on top, feeding all the strip wires down through the opening into the base.
3. Fix the shape to the base from below with the first two M3 x 8 mm screws (2.5 mm hex key). They thread into the
   printed holes; do not overtighten.

### 5. Solder the dimmer board

All parts go on the top side of the board (the side with the printing) and are soldered on the underside. Work from
the lowest part to the tallest, so the board rests flat on the table while you solder. Helping hands make this easier.

1. **DIP-8 socket and NE555.** Solder the socket so its notch matches the half-circle mark on the board, then press
   the 555 into it with its notch or dot on the same side.
2. **Micro-USB socket.** Push it in; the large holes hold its mounting legs and fix it firmly. Solder the legs and
   only the two small pins that have pads (power and ground). The data pins are not used.
3. **Resistors, capacitors and diodes.** The two 1 kohm resistors go in either way round. The two 0.1 uF capacitors
   have a stripe and a shorter leg on the minus side; put that side at the minus sign on the board. The two 1N4148
   diodes have a black band that goes to the side with the thick line on the board. Solder and trim the legs (wear
   glasses: trimmed legs fly).
4. **Battery holders.** Fit the four holders so their + and - marks match the board, solder and trim.
5. **MOSFET.** Its metal back faces the batteries (the thick line on the board's symbol). Solder and trim.
6. **Potentiometer.** Its shaft points outwards, away from the board. Solder and trim.
7. **Toggle switch.** Either way round. Keep it at a right angle to the board while you solder, or it will not line up
   with the opening in the lid.

### 6. Connect the strip

Solder all the red wires to any of the holes in the group marked "Neon +" and all the black wires to any of the holes
marked "Neon -". Insert each wire from the top and solder underneath.

### 7. Test

Insert four AA batteries or plug in a micro-USB cable from any USB charger or computer port. The toggle has three
positions: middle is off, pushed away from the front is batteries, pulled towards the front is USB. It is fine to
have batteries in and the cable plugged in at the same time; the switch only ever connects one of them. Turn the
potentiometer: the strip should dim smoothly from bright to almost off.

### 8. Close the base

1. Push the printed dial onto the potentiometer shaft and the toggle cap onto the switch lever.
2. Fit the board into the base: the MOSFET sits under the opening with the grid, the toggle switch comes through the
   open pill-shaped opening and the potentiometer comes through the hole at the front.
3. Secure the board with the last four M3 x 8 mm screws.

### Troubleshooting

- **Nothing lights.** Check the toggle position and the batteries' direction. Check that red goes to Neon + and black
  to Neon -; a reversed piece stays dark.
- **One piece is dark.** Its wire joint is broken or it was cut away from a copper mark. Re-solder, or cut a new piece.
- **Full brightness only, the knob does nothing.** Check the 555 orientation in its socket, the two diodes' direction
  and the capacitors' minus side.
- **Works on USB but not on batteries (or the other way).** Check the battery holder polarity and the solder joints of
  the toggle switch and the two USB power pins.
- **The dial is loose.** Add a drop of glue inside the dial, or a turn of tape on the shaft.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-desktop-led-neon-sign/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=desktop-led-neon-sign)
- [Bill of Material (PDF)](docs/Desktop%20LED%20Neon%20Sign%20with%20Dimmer%2C%20USB%20or%20AA%20Power%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Desktop%20LED%20Neon%20Sign%20with%20Dimmer%2C%20USB%20or%20AA%20Power%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 14 print files (STL and 3MF): cactus, pineapple and planet shapes, housing top and bottom, dial and toggle cap, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructables, published 2022-12-05, last modified 2023-03-13`): the STL and 3MF files in `files/` and the author's step photos in `images/`; and in `pcbway/` the dimmer board's component list from the designer's PCBWay project, unchanged.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and the licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: DIY Machines, Make Your Own Customisable Desktop LED Neon Signs / Lights - https://www.instructables.com/Make-Your-Own-Customisable-Desktop-LED-Neon-Signs-/ (`Instructables, published 2022-12-05, last modified 2023-03-13`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, Make Your Own Customisable Desktop LED Neon Signs / Lights, with its print files and photos, was published by DIY Machines under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt` and `docs/upstream-instructable.json`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. The dimmer board is the designer's PCBWay shared project, shared there under CC BY-SA 3.0.

Changes in this repository: a Bill of Material with US-available parts naming the exact switch, socket, potentiometer and strip types the board takes, the dimmer board as a named purchase from the designer's PCBWay project, and a rewritten build guide. Print files unchanged.
