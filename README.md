# RetroBrik Bartop Arcade

![RetroBrik](picture.webp)

## CAD files

This bartop has been designed using FreeCAD.
All CAD source files are in the `cad/` folder:

- **arcade.fcstd**: all parts assembly,

wood parts:

- **side.fcstd**, left and right sides,
- **top.fcstd**,
- **control_panel.fcstd**,
- **control_panel_front.fcstd**,
- **connector_panel.fcstd**, back connectors panel,
- **back_trapdoor.fcstd**,
- **back_trapdoor_cleat.fcstd**,
- **bottom_trapdoor.fcstd**,
- **bottom_trapdoor_cleat.fcstd**,
- **marquee_bottom.fcstd**, the bottom side of the marquee with speakers holes,
- **screen_support.fcstd**,

glass and finishing parts:

- **screen_glass.fcstd**,
- **marquee.fcstd**, marquee glass and its finishing parts,
- **back_top_L_profiling.fcstd**

other (place holders for 3D model):

- **LP097X02.fcstd**, LCD display used in some iPads,
- **ZIPPY_joystick.fcstd**,
- **SANWA_osbn_24.fcstd**,
- **sfx_power.fcstd**, SFX power supply,
- **sfx_power_bracket.fcstd**,
- **speaker_grid.fcstd**,

You can also find `.step` files in `cad/step/` folder.
There is also drill and cut PDF files in `cad/drill_and_cut/` folder.

## Artwork

In the `artwork/` folder, you can find Gimp template XCF files to create your own
artwork sized according each bartop part.

## Hardware choices

### Display

I have selected LP097X02 LCD display for this project because it:

- is inexpensive and easy to find,
- has very good view angles,
- has 4:3 ratio, which is best for retrogaming,
- provides good image quality (brightness, colors).

It was used by Apple iPad 1 and iPad 2.

I have connected it to RaspberryPi HDMI using an HDMI to LVDS convertion board.

![Display](pictures/display.webp)

### System

Considering the available space, a RaspberryPi has been used.

![Inside back](pictures/inside_back.webp)

## Implementation tips

### Decoration

Make your graphic elements at a 1:1 scale at 150 dpi. Print them on matte
monomeric vinyl, with UV lamination.

## Screen protection glass

For screen protection, I recommend using safety glass instead of plexiglass.
Indeed, it is more sustainable against stripe marks.

You can back paint it to let transparent only the area for the display.

## Control panel protection

I recommend using 0.75mm plexiglass plate to protect the control panel
decoration. Moreover, it is advised to bend the plate to cover the top and the
front of the control panel, and not only the top.

![Control panel protection](pictures/control_panel_protection.webp)
