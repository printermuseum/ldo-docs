<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron-trident/build-faq from 2026-12-25. Text and pictures belong to LDO Motors.

# Build Notes/FAQ - LDO Documentation

## Build Notes

This build note will help identify variations from the [Official Voron Trident Assembly Manual](https://github.com/VoronDesign/Voron-Trident/blob/79750725c457ceb16260322cf83922eb3b04ed33/Manual/Assembly_Manual_Trident.pdf) as of July 18, 2023. To avoid issues with changes to the official manual (such as page number changes), we recommend using our link to the correct version for these notes. We tried our best to capture all of the changes.  Please let us know of other changes you discover via our channel #ldo\_motors on the [Voron Discord Server](https://discord.com/channels/460117602945990666/710952853514223617).

**NOTE: Due to the tight tolerances of the extrusions and roll-in t-nuts it is advisable to either test fit before assembly to identify the sides of the extrusions that fit the best or to pre-load the t-nuts into the extrusions.**

**\*\*\* IMPORTANT \*\*\*** - Preload T-Nut Bars for rails  (\*\*[**watch the Maple Leaf Makers video**](https://www.youtube.com/watch?v=hpkN9NHoKiY)  for preloading for the 250 build.  But for 300 build please note that the bottom extrusion will have different regular T-nut placements.) The video shows pre-loading the regular T-Nuts but it is **NOT** necessary.

**PAGE 8** The brass M5 Precision Spacers are used in place of the M5 Shim.  This will be for all M5 Shims in the guide unless noted.

**PAGE 14** For the LDO 300 Cube build the H Extrusion is 380mm in length, which has one end tapped and the E Extrusion is also 380mm without any tapped ends.

**PAGES 17-20** The kit uses T-Nut Bars in place of the T-Nuts for mounting the rails.  They need to be pre-loaded as you assemble the frame, since they CANNOT be inserted afterwards. Also, note that the X-Axis T-Nut Bar has different holes compared to the others.  Look ahead in the manual on mounting the rails to help clarify the orientation of the T-Nut Bars. R2 Upgrade builds require the T-Nut Bar to be placed on the side of the Z-Axis extrusion; refer to the official Voron documentation.

**Note: the 250 T-Nut Bars (shown below) differ from the 300 T-Nut Bars.  Use the one that is different from the others for the X-Axis for both sizes.**

[Try out new Beta Guide for Trident R2](https://make.ldomotion.com/voron-trident-r2/)

![](../../../_files/vt-wire-guide/tridenttbar.png)

**PAGE 48** SKIP The kit does not use hall effect endstops

**PAGE 79** You can find the Leadbolt nuts attached to the leadscrews in the Z Linear Motor box.

**PAGE 81** The POM nut is oriented so the flange extends into the part and the accented part is flush.  The POM nut should be able to move freely, otherwise the lock nut is too tight.

![](../../../_files/vt-wire-guide/tridentpomnut.png)

**PAGE 82** The POM nut should be able to move freely, otherwise the lock nut is too tight. Print [this Z carriage rear](https://github.com/VoronDesign/Voron-Trident/blob/5cfb431a7cb125a50d4380bead559b8f1a87e126/STLs/Z_Assembly/z_carriage_rear_2hole.stl) to be compatible with our cable chains.

**PAGE 135** Use M3x25 wafer head screw instead of the M3x30 SHCS for the inductive probe

**PAGE 140** Remove the protective plastic film from the bed.  After applying the magnetic sheet, carefully trim the holes for mounting the bolts on Page 158.

**PAGE 141** SKIP The heater pad is already pre-applied

**PAGE 142** SKIP The heater fuse is already pre-installed

**PAGE 143** Use the M4 screw rather than the M3x6 SHCS and serrated washer directly fastened to the aluminum plate - this is where you attach the bed PE (protective earth) cable to ground the build plate. Remove the serrated washer from the aluminum plate, this will be used later to attach the ground wire to the frame.  The cable is found in the Power Cables bag labeled BED PE.

**PAGE 144** Use the [LDO Z endstop printed part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/nozzle_probe_ldo.stl) and PCB. See the wiring guide for your specific printer for details

**PAGE 145** Follow only the installation of the 5mm Shaft

**PAGE 146** Use the [LDO bed connection printed part](https://github.com/MotorDynamicsLab/LDOVoronTrident/blob/master/STLs/bed_wago_mount.stl). See the wiring guide for your specific printer for details

**PAGE 147** The bed frame extrusion will vary from the 175mm shown in the guide.  For 300 build the size will be 200mm from the edge on the center extrusion.

**PAGE 158** Use M3x20 SHCS for bed mounting

**PAGE 159** Use M3x25 SHCS for probe mounting

**PAGE 162-163** The Trident Kit supports the build of the Stealthburner + Clockwork 2.  Follow the [Stealthburner manual](https://github.com/VoronDesign/Voron-Stealthburner/blob/main/Manual/Assembly_Manual_SB.pdf) and our [Stealthburner + Clockwork 2 guide](https://www.ldomotion.com/p/guide/Voron-Stealthburner-Kit-Revision-C).

**PAGE 165** Use the [LDO Z chain anchor](https://github.com/MotorDynamicsLab/LDOVoronTrident/blob/master/STLs/ldo_z_cable_anchor.stl)

**PAGE 168** Use the [LDO right deck cover](https://github.com/MotorDynamicsLab/LDOVoronTrident/blob/master/STLs/ldo_deck_wire_cover_right.stl)

**PAGE 170** The LDO deck panel has a 4mm nominal thickness, use deck\_support\_4mm instead of its 3mm counterpart. 6 pieces are needed, if you follow our 250 wiring guide.

**PAGE 173** Follow the orientation according to the build size [250mm](../wiring-guide-250-rev-a/index.html#installing-the-din-rails)(Rev.A/C) and for the [300mm](../wiring-guide-rev-a/index.html#installing-the-din-rails) (Rev.A/C). If your kit is [Rev. D](../wiring-guide-rev-d/index.html#installing-the-din-rails), then please follow this link.

**PAGE 181** Use the [LDO Beefy Raspberry Pi Mount](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/beefy_raspberry_bracket.stl)

**PAGE 183** SKIP The kit uses the Octopus to supply the 5v power for the Raspberry PI

**PAGE 188** Use the Rev A, B, C [LDO plug panel](https://github.com/MotorDynamicsLab/LDOVoronTrident/blob/master/STLs/power_inlet_1.2mm.stl) and for Rev D, use [*power\_inlet\_adamstech*](https://github.com/VoronDesign/Voron-Trident/blob/main/STLs/Skirt/rear_skirt_power_adamstech.stl). See the wiring guide for your printer for details

**PAGE 191** SKIP. See the wiring guide for your specific printer for details

**PAGE 195** SKIP The kit uses the Octopus to supply the 5v power for the Raspberry PI

**PAGE 198** SKIP The kit uses the X/Y Endstop PCB board

**PAGE 208-212** SKIP The kit uses a combined inlet and other changes. See the wiring guide for your specific printer for details.

**PAGE 213** Use two M3x6 FHCS since the included cable chain ends have 2 holes. Follow [this link](../../../guides/cable-chain-guide/index.html) for cable chain guide. Pay attention that the top of the cable chain ends needs to be reversed.

**PAGE 215-219** SKIP The kit uses different electrical components. See the wiring guide for your specific printer for details and [LDO Toolhead Wiring Kit](../../toolhead-harness/index.html)

**PAGE 220** Use the extrusion slot covers for the B motor wires, so zip tie loops are optional.

**PAGE 222-223** When running wires in the cable chain, it is important to keep the wires loose.  Pulling the wires tight inside the cable chain will result in excessive wire fatigue and possible premature wire breaks.

**PAGE 224**  SKIP The kit uses toolhead PCB

**PAGE 226** Use two M3x6 FHCS since the included cable chain ends have 2 holes

**PAGE 231** Use M3x10 SHCS instead of M3x8 SHCS for the gantry cover

**PAGE 232**  Use the cable sleeve for the wire bundle.

**PAGE 240** SKIP The kit uses [Touchscreen](https://github.com/MotorDynamicsLab/LDOVoronTrident/tree/master/STLs/BTT%20Pi%20TFT4.3%20Mount) with KlipperScreen

**KlipperScreen** - To install the software follow the directions on <https://github.com/jordanruthe/KlipperScreen/blob/master/docs/Installation.md>

* Use Identifier "DPI-1" for the configuration
* Users who received the Waveshare touchscreen, print this [mod](https://github.com/VoronDesign/VoronUsers/tree/master/printer_mods/jeoje/4.3_Inch_Touchscreen_Mount/STL/2.4) to install your touchscreen display.
* Users who received the BigTreeTech touchscreen, print the mount from [here](https://github.com/MotorDynamicsLab/LDOVoronTrident/tree/master/STLs/BTT%20Pi%20TFT4.3%20Mount).
* Use this [guide](../../../guides/btt-43-rotate-guide/index.html) to rotate the screen

**PAGE 242-244** SKIP The kit uses KlipperScreen

**PAGE 247** SKIP The kit uses KlipperScreen

**PAGE 257** SKIP The kit uses different electrical components. See the wiring guide for your specific printer for details

**PAGE 276-281** SKIP Please follow our guide for  [Nevermore mod here](https://ldomotion.com/guides/nevermore-v5-duo---trident)

**PAGE 282** SKIP The kit uses different electrical components. See the wiring guide for your specific printer for details

## FAQ
