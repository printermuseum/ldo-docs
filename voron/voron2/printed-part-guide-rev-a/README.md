<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron2/printed-part-guide-rev-a from 2026-12-25. Text and pictures belong to LDO Motors.

# Rev. A/B Printed Parts Guide (Voron 2.4 Kit) - LDO Documentation

Refer to the **Part Printing Guidelines** section of the official [assembly manual](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/Manual/Assembly_Manual_2.4r2.pdf) for general print settings. For the latest parts files, visit the Voron [GitHub repository](https://github.com/VoronDesign/Voron-2). If you do not have the means to print your own parts in ABS, the [Voron Print It Forward program](https://pif.voron.dev/) is a great option to obtain the parts at a very reasonable cost. If you do plan on printing the parts, refer to the following directions for LDO kit-specific options:

## Colour Coding

* 🟣 **Purple** - These are not optional and must be printed for our kit to work.
* 🔵 **Blue** - These are optional parts/changes that improve fit, appearance, or quality of life.

## Printed Parts

* 🟣 **Nozzle Probe** - Our kit includes a Z endstop PCB for better modularity; use [this part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/nozzle_probe_ldo.stl) instead.
* 🟣 **Clockwork2 Parts** - These parts from [here](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/LDOSBCW2MountCover/Stealthburner_CW2_LDOPCB.3mf) are required so the toolhead PCB can mount to the Clockwork2 extruder.
* 🟣 **Cable Chain Parts** - Our cable chain ends use the 2-hole configuration. When printing parts that interface with cable chains, always use the **2hole** version instead of **3hole** (e.g. *xy\_joint\_cable\_bridge\_2hole* instead of *xy\_joint\_cable\_bridge\_3hole*).
* 🟣 **Plug Panel** - Our kits ship with 1.2mm AC inlets with integrated switches. Use [*power\_inlet\_IECGS\_1.2mm*](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Skirts/power_inlet_IECGS_1.2mm.stl) instead of *power\_inlet\_filtered* or *power\_inlet\_IECGS\_1mm*.
* 🟣 **MGN12 rail for X axis** - Our kits come with a single MGN12 linear rail that replaces the old double MGN9 rail X axis setup. Print the XY joints [here](https://github.com/VoronDesign/Voron-2/tree/Voron2.4/STLs/Gantry/X_Axis/XY_Joints), and X carriage from [here](https://github.com/VoronDesign/Voron-2/tree/Voron2.4/STLs/Gantry/X_Axis/X_Carriage).
* 🟣 **XY Endstop** - Our kit includes the [XY microswitch PCB](https://github.com/VoronDesign/Voron-Hardware/tree/master/Microswitch_Endstop); print [*[a]\_endstop\_pod\_D2F\_switch*](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Gantry/X_Axis/XY_Joints/%5Ba%5D_endstop_pod_D2F_switch.stl) instead of *[a]\_endstop\_pod\_hall\_effect*.
* 🟣 **Breakout PCB Mount** - This [part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/toolhead_breakout_pcb_bracket.stl) works with the toolhead breakout PCB. Use 4 M2x10 self-tapping screws to attach the PCB to the part. Also print a [DIN clip](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Electronics_Bay/pcb_din_clip_x3.stl) to mount onto the DIN rail.
* 🟣 **Controller Mount** - Our Rev. A kits ship with the BigTreeTech Octopus V1.1 controllers; the corresponding PCB mount can be found [here](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Electronics_Bay/Controller_Mounts/Octopus_bracket_set.stl). Don't forget to also print two [DIN clips](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Electronics_Bay/pcb_din_clip_x3.stl).
* 🟣 **Heatbed Wiring Mount** - Print [this part](https://github.com/MotorDynamicsLab/LDOVoronTrident/blob/master/STLs/bed_wago_mount.stl) to mount the WAGO terminals and PCB, which are used to break out the heatpad power and thermistor cables.
* 🔵 **Beefy Raspberry Pi Mount** - [This](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/beefy_raspberry_bracket.stl) optional Raspberry Pi mount uses two DIN clips instead of one for an extra secure grip on the DIN rails. **Tip**: If you find it difficult to insert the USB/Ethernet cables due to a lack of space, try rotating the RPi in relation to its mount.
* 🔵 **Deck Support Clips** - Our kit ships with 4mm deck panels; using [4mm deck support clips](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Panel_Mounting/deck_support_4mm_x8.stl) will help prevent the deck from potential sagging.
* 🟣 **LED/Fan Splitter Spacer** - Our kits ship with LED strips and an LED splitter PCB. Print 2x of this [part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/led_fan_pcb_spacer_x2.stl) to mount the splitter PCBs to a 2020 extrusion.
* 🔵 **LED Light Clip** - The included LED light strips can be mounted using these [bar clips](https://github.com/VoronDesign/VoronUsers/blob/master/printer_mods/eddie/LED_Bar_Clip/LED_Bar_Clip_Misumi_version2.stl) by eddie. In total, you will need 36 or 42 clips for V2-300 and V2-350 respectively.
* 🔵 **Handlebar Spacer** - This optional [part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/handlebar_spacer_x4.stl) offsets the top panel thickness and helps mount the included aluminum handlebar. Mount with M5x14 screws and M5 T-Nut Hammer Heads.
* 🔵 **Z stoppers** - Totally optional [stoppers](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/z_rail_stop_x4.stl) that you can install at the top of the Z linear rails to prevent the carts from falling out.
* 🔵 **LDO Insert** - Show some LDO love and print this [optional insert](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/ldo_bestagon_insert.stl) that can be installed into the skirts on your machine.
* 🔵 **Exhaust Filter** - The [exhaust filter](https://github.com/VoronDesign/Voron-2/tree/Voron2.4/STLs/Exhaust_Filter) is optional since the kit includes only parts for the Nevermore filter.  The kit does NOT include the necessary fan for this assembly.
* 🔵 **Z Belt Cover A** - This modified [z-belt cover A](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/z_belt_cover_a_led.stl) allows for the routing of the LED strips through the Z-belt opening as an alternate path.

## Mods

* **LDO Door Handles/Hinges** - The LDO alternative set of [handles and hinges](https://github.com/MotorDynamicsLab/LDOVoron2/tree/main/STLs/LDO%20Door) has a special spot to display your unique LDO Voron Kit #.  You can use either M3x30, M3x35 or M3x40 SHCS screws for the hinges.  You will also need the standard door [latches](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Panel_Mounting/Front_Doors/latch_x2.stl).
* **Klicky Probe** - We include parts for the optional Klicky probe mod by jlas1; check out more info on the mod [here](https://github.com/jlas1/Klicky-Probe).
* **Nevermore Filter** - Our Rev.A kits include parts to build a [Nevermore Micro V5 Duo](https://github.com/nevermore3d/Nevermore_Micro) by 0dsk4. Print the version which uses 3x6 magnets. If you decide to build the Nevermore filter, print this [exhaust cover](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/exhaust_cover.stl) with the stock [exhaust grill](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Exhaust_Filter/exhaust_filter_grill.stl) to seal the back panel.
* **Steppy Keychain** - Last but not least, your kit comes with the [Steppy mascot](https://github.com/LDOMotors/steppy) keychain kit; you will need these printable parts.
* **Purge Bucket** - Starting from Rev. B, our kit includes a brass brush which you can convert into an automated nozzle scrubber using this [mod](https://github.com/VoronDesign/VoronUsers/tree/main/orphaned_mods/edwardyeeks/Decontaminator_Purge_Bucket_%26_Nozzle_Scrubber). Our build plate is slightly taller than standard, so modified sheet stop files can be printed [here](https://github.com/MotorDynamicsLab/LDOVoron2/tree/main/STLs/Purge%20Bucket).
