<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron2/build-faq from 2026-12-25. Text and pictures belong to LDO Motors.

# LDO V2.4 Kit Build Notes - LDO Documentation

## Build Notes

This build note will help identify variations from the [Official Voron V2.4 Assembly Manual](https://github.com/VoronDesign/Voron-2/blob/de7e89de1908e525d6d10eda453298bd9cc83d3b/Manual/Assembly_Manual_2.4r2.pdf) as of July 18, 2023, to avoid issues changes to the official manual such as page number changes we recommend using our link to the correct version for these notes. We tried our best to capture all of the changes.  Please let us know of other changes you discover via our channel #ldo\_motors on the [Voron Discord Server](https://discord.com/channels/460117602945990666/710952853514223617)

**NOTE: Due to the tight tolerances of the extrusions and roll-in t-nuts it is advisable to either test fit before assembly to identify the sides of the extrusions that fits the best or to pre-load the t-nuts into the extrusions.**

**PAGE 19** The brass M5 Precision Spacer are used in place of the M5 Shim. This will be for all M5 Shims in the guide unless noted.

**Page 29-30** This is a good time to install the deck supports. The LDO deck panel has a 4mm nominal thickness, use [deck\_support\_4mm](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Panel_Mounting/deck_support_4mm_x8.stl) instead of its 3mm counterpart.

**PAGE 39** Follow the [Connecting Steppers](../wiring-guide-rev-d/index.html#connecting-steppers) according to the wiring guide.

**PAGE 54** Remove the protective plastic film from the bed.  After applying the magnetic sheet, carefully trim the holes for mounting the bolts on Page 59.

**PAGE 55** SKIP The heater pad is already pre-applied. For LDO Rev. C or later kits please refer to this section in the [V2.4 Rev. C Wiring Guide](../wiring-guide-rev-c/index.html#wiring-the-bed-heater) or the [V2.4 Rev. D Wiring Guide](../wiring-guide-rev-d/index.html#wiring-the-bed-heater).

**PAGE 56** SKIP The heater fuse is already pre-installed

**PAGE 57** Use the M4x6 BHCS that should already be attached to the bed.

**PAGE 59** Use M3x20 SHCS rather than the M3x16 SHCS since the bed and spacers are thicker

**PAGE 88** Do not use the holes on the ends of the rails, use the second ones from the ends

**Page 104** Use the black M5 Washer instead of the M5 Shim cause it looks nicer.

**PAGE 114-116** We recommend completing steps on page 115-116 then use the rubber rail stopper under the Z joints mid rail.  This will allow you to set the Gantry on page 114 on the joints without the need for long zipties.

**PAGE 129-130** If you are building Clockwork 2 double-check that you have the correct X-Carriage and follow the instructions in the [Stealthburner manual.](https://github.com/VoronDesign/Voron-Stealthburner/blob/main/Manual/Assembly_Manual_SB.pdf)

**PAGE 143** We recommend you [insulated the inductive probe](../wiring-guide-rev-d/index.html#insulating-the-z-probe) prior to installation.

**PAGE 145** SKIP The kit does not use hall effect endstops

**PAGE 146-147** The V2.4r 2 Kit supports the build of the Stealthburner + Clockwork 2. Follow the assembly of [Stealthburner manual](https://github.com/VoronDesign/Voron-Stealthburner/blob/main/Manual/Assembly_Manual_SB.pdf)

1. For Rev. A and B Kits with one piece Afterburner toolhead PCB follow our [guide here.](https://www.ldomotion.com/p/guide/Voron-Stealthburner-Clockwork-2-LDO-Toolhead-PCB-Revised)
2. For Rev. C Kits with the two piece Stealthburner toolhead PCB, follow the [guide here.](https://www.ldomotion.com/p/guide/Voron-Stealthburner-Kit-Revision-C)

**PAGE 149**  The kit wiring differs from the manual please refer to the [LDO wiring guide](../wiring-guide-rev-d/index.html). The kit does not use a 5V PSU.

**PAGE 150** Use the [LDO Beefy Raspberry Pi Mount](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/beefy_raspberry_bracket.stl)  （Ps: it does not apply for rev D kits）

**PAGE 152** SKIP The kit does not use a 5V PSU

**PAGE 156** Use the 1.0mm AC inlets with integrated switches [plug panel](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Skirts/power_inlet_IECGS_1mm.stl). Please refer to the [LDO wiring guide](../wiring-guide-rev-d/index.html).

**PAGE 158-160** Use the [LDO Z endstop printed part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/nozzle_probe_ldo.stl) and PCB. See the [wiring guide](../wiring-guide-rev-a/index.html#wiring-the-z-endstop) for your specific printer for details

1. **PAGE 159** Follow only the installation of the 5mm Shaft

**PAGE 162** SKIP The kit uses the X/Y Endstop PCB board

**PAGE 163** Follow only the step for the XY Endstop board

**PAGE 169** SKIP The kit does not use a support bracket.

**PAGE 170-171** Refer to the [wiring guide](../wiring-guide-rev-d/index.html#preparing-the-mainboard-ldo-voron-leviathan-board) for Leviathan and electronics general placement

**PAGE 172** SKIP The kit does not use a 5V PSU

**PAGE 174-178** Follow the instruction in the [LDO guide](https://ldomotion.com/p/guide/VORON-Leviathan-V12) for configuring the Leviathan controller board

**PAGE 182-183** SKIP The kit uses a combined inlet and other changes. See the wiring guide for your specific printer for details

**PAGE 186-189** SKIP See the [wiring guide](../wiring-guide-rev-d/index.html) for details

**PAGE 190** SKIP The kit uses the Leviathan to supply the 5v power for the Raspberry PI. Depending on revision of the kit it maybe either be powered by USB or a PCB power adapter.

**PAGE 191** Depending on the revision of the kit please refer to the [LDO wiring guide](../wiring-guide-rev-d/index.html) and follow the appropriate steps

**PAGE 192-193** SKIP The kit uses different electrical components. See the wiring guide for your specific printer for details

**PAGE 194-195** When running wires in the cable chain, it is important to keep the wires loose.  Pulling the wires tight inside the cable chain will result to excessive wire fatigue and possible pre-mature wire breaks.

**PAGE 196** SKIP The kit uses a toolhead PCB. For the one piece Afterburner toolhead PCB and two piece Stealthburner PCB see the wiring [Toolhead PCB section](../wiring-guide-rev-a/index.html#wiring-the-toolhead-pcb) and [LDO Toolhead Wiring Kit](../../toolhead-harness/index.html)

**PAGE 205-209** SKIP The kit uses different electrical components. See the wiring guide for your specific printer for details

**PAGE 214-216 & 220-221** Depending on the kit revision the screen instuctions will differ

1. For Rev. A please follow the manual
2. For Rev C/D please use The BigTreeTech touchscreen, print the mount from [here](https://github.com/MotorDynamicsLab/LDOVoronTrident/tree/master/STLs/BTT%20Pi%20TFT4.3%20Mount) and wiring [here.](../wiring-guide-rev-c/index.html#ethernet-and-lcd)

**PAGE 234** Use the [alternate Z-belt cover](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/z_belt_cover_a_led.stl) if you routed the LED wires through the Z-motor opening.

**PAGE 250-253 & 256** SKIP Please follow our guide for  [Nevermore mod here](https://ldomotion.com/guides/nevermore-v5-duo---v24)
