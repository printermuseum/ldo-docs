<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron2/printed-part-guide-rev-d from 2026-12-25. Text and pictures belong to LDO Motors.

# Rev. D Printed Parts Guide (Voron 2.4 Kit) - LDO Documentation

Refer to the **Part Printing Guidelines** section of the official [assembly manual](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/Manual/Assembly_Manual_2.4r2.pdf) for general print settings. For the latest parts files, visit the Voron [GitHub repository](https://github.com/VoronDesign/Voron-2). If you do not have the means to print your own parts in ABS, the [Voron Print It Forward program](https://pif.voron.dev/) is a great option to obtain the parts at a very reasonable cost. If you do plan on printing the parts, refer to the following directions for LDO kit-specific options:

## Colour Coding

* 🟣 **Purple** - These are not optional and must be printed for our kit to work.
* 🔵 **Blue** - These are optional parts/changes that improve fit, appearance, or quality of life.
* 🟢 **Green** - These are printed parts already provided in the kit.

## Printed Parts

| Part | Image | Description |
| --- | --- | --- |
| 🟣 **Stealthburner Toolhead** |  | Our kit ships with parts to make the Stealthburner + Clockwork 2 toolhead. Print the Stealthburner and Clockwork 2 parts [here](https://github.com/VoronDesign/Voron-Stealthburner/tree/main/STLs). |
| 🔵 **Custom CW2 Cable Cover** |  | While the standard Clockwork 2 *cable\_door* will fit with our kit, we also provide parts to use this custom [cable door](https://github.com/MotorDynamicsLab/Nitehawk-SB/blob/master/STLs/cw2_captive_pcb_cover.stl) - which is designed to hold a captive screw and an external chamber thermistor.   BETA: for CW2.5 use this custom [cable door](https://github.com/MotorDynamicsLab/Nitehawk-SB/blob/master/STLs/cw2.5_pcb_cover_for_captive_screw.stl) (official support TBD) - additional hardware not included. |
| 🟢 **CW2 PCB Spacer** |  | This small [*pcb\_spacer*](https://github.com/VoronDesign/Voron-Stealthburner/blob/main/STLs/Clockwork2.5/%5Ba%5D_pcb_spacer.stl) is used to attach the Nitehawk PCB onto the Clockwork 2 extruder. Provided in the kit. |
| 🟣 **XY Endstop** |  | Our kit includes the [XY microswitch PCB](https://github.com/VoronDesign/Voron-Hardware/tree/master/Microswitch_Endstop); print [*[a]\_endstop\_pod\_D2F\_switch*](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Gantry/X_Axis/XY_Joints/%5Ba%5D_endstop_pod_D2F_switch.stl) instead of *[a]\_endstop\_pod\_hall\_effect*. |
| 🟢 **Nitehawk Adapter PCB Mount** |  | This [part](https://github.com/MotorDynamicsLab/Nitehawk-SB/blob/master/STLs/usb_adapter_mount.stl) is used to mount the Nitehawk USB adapter PCB. The kit includes the printed base but not the optional cover. |
| 🔵 **Nitehawk Adapter PCB Cover** |  | [This part](https://github.com/MotorDynamicsLab/Nitehawk-SB/blob/master/STLs/usb_adapter_mount.stl) works with the mount base to cover the USB adapter PCB. Use 3 M3x10 SHCS screws to attach the base, adapter PCB, and cover together. |
| 🟢 **DIN Clip** |  | Four [*pcb\_din\_clips*](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Electronics_Bay/pcb_din_clip_x3.stl) are provided in the kits. One is used to work with the Nitehawk adapter PCB mount. Two are used to install the Leviathan board. |
| 🟢 **Leviathan Bracket Left/Right** |  | Our Rev. D kits ship with the Leviathan mainboard. These [printed brackets](https://github.com/MotorDynamicsLab/Leviathan/blob/master/STLs/Leviathan_bracket_set.stl) work with the *DIN clips* to mount the mainboard to the DIN rails. Use M2x10 self-tapping screws to attach the *DIN clips* to the brackets and M3x8 SHCS to install the brackets to the PCB. |
| 🟢 **LDO Nozzle Probe** |  | Our kit includes a custom Z endstop PCB for nozzle probing; the [printed part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/nozzle_probe_ldo.stl) is provided in the kit. |
| 🟣 **Cable Chain Parts** |  | Our cable chain ends use the 2-hole configuration. When printing parts that interface with cable chains, always use the **2hole** version instead of **3hole** (e.g. *xy\_joint\_cable\_bridge\_2hole* instead of *xy\_joint\_cable\_bridge\_3hole*) or use our version with hole offsets for more flexibility with [this part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/cw2_offset_chain_anchor.stl). |
| 🟣 **Plug Panel** |  | Our kits ship with 1.0mm AC inlets with integrated switches. Use [*power\_inlet\_IECGS\_1mm*](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Skirts/power_inlet_IECGS_1mm.stl)*.* |
| 🟢 **Bed Wago Mount** |  | This is used to mount the WAGO terminals and a 2x2 XH splicer PCB, which are used to break out the heatpad power and thermistor cables. Requires 2x M3x8 SHCS and 2x heatset inserts. This [part](https://github.com/MotorDynamicsLab/LDOVoronTrident/blob/master/STLs/bed_wago_mount.stl) is provided as part of the kit. |
| 🟣 **Wago 221-415 Mount** |  | [This](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Electronics_Bay/wago_221-415_mount_3by5.stl) is used to mount the 221-415 WAGO terminals, which are used to break out the cables below the deck. |
| 🟢 **LED/Fan Splitter Spacer** |  | Our kits ship with 2x LED strips and 2x PCB fans which need to be joined together using a splitter PCB. Two [splitter spacers](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/led_fan_pcb_spacer_x2.stl) are provided to mount these PCBs to a 2020 extrusion. |
| 🟢 **Stealthburner LED Diffuser** |  | This is a standard [part](https://github.com/VoronDesign/Voron-Stealthburner/blob/main/STLs/Stealthburner/%5Bc%5D_stealthburner_LED_diffuser.stl) in the Stealthburner toolhead used to diffuse the neopixel LED. This part is provided as part of the kit and is printed in clear PETG. |
| 🟣 **Touch Screen Mount** |  | For mounting the BigTreeTech 4.3" touchscreen, print the part [here](https://github.com/MotorDynamicsLab/LDOVoronTrident/tree/master/STLs/BTT%20Pi%20TFT4.3%20Mount). Do not print the *mini12864* parts under *STLs/Skirt*. |
| 🔵 **Deck Support Clips** |  | Our kit ships with 4mm deck panels; using [4mm deck support clips](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Panel_Mounting/deck_support_4mm_x8.stl) will help prevent the deck from potential sagging. |
| 🔵 **LED Light Bar** |  | The included COB LED light strips can be mounted using these [light strip mounts](https://github.com/MotorDynamicsLab/LDOVoron2/tree/main/STLs/COB%20Light%20Strip). |
| 🔵 **Handlebar Spacer** |  | This optional [part](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/handlebar_spacer_x4.stl) offsets the top panel thickness and helps mount the included aluminum handlebar. Mount with M5x14 screws and M5 T-Nut Hammer Heads. |
| 🔵 **Z stoppers** |  | Totally optional [stoppers](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/z_rail_stop_x4.stl) that you can install at the top of the Z linear rails to prevent the carts from falling out. |
| 🔵 **LDO Insert** |  | Show some LDO love and print this [optional insert](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/ldo_bestagon_insert.stl) that can be installed into the skirts on your machine. |
| 🔵 **Exhaust Filter** |  | The standard [exhaust filter](https://github.com/VoronDesign/Voron-2/tree/Voron2.4/STLs/Exhaust_Filter) is optional since the kit includes only parts for the Nevermore filter.  The kit does NOT include the necessary fan for this assembly. |
| **ADXL Mount** |  | The  [ADXL mount](https://github.com/VoronDesign/Voron-Stealthburner/blob/main/STLs/Stealthburner/ADXL345_Mounts/sb_adxl_mount_ldo_15mm_c_c.stl) is not needed since the Nitehawk-SB has an integrated ADXL on the board. |
| 🔵 **Z Belt Cover A** |  | This modified [z-belt cover A](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/z_belt_cover_a_led.stl) allows for the routing of the LED strips through the Z-belt opening as an alternate path. |

## Mods

* **LDO Door Handles/Hinges** - The LDO alternative set of [handles and hinges](https://github.com/MotorDynamicsLab/LDOVoron2/tree/main/STLs/LDO%20Door) has a special spot to display your unique LDO Voron Kit #.  You can use either M3x30, M3x35 or M3x40 SHCS screws for the hinges.  You will also need the standard door [latches](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Panel_Mounting/Front_Doors/latch_x2.stl).
* **Klicky Probe** - We include parts for the optional Klicky probe mod by jlas1; check out more info on the mod [here](https://github.com/jlas1/Klicky-Probe).
* **Nevermore Filter** - Our kits include parts to build a [Nevermore Micro V5 Duo](https://github.com/nevermore3d/Nevermore_Micro) by 0dsk4. Print the version which uses 3x6 magnets. If you decide to build the Nevermore filter, print this [exhaust cover](https://github.com/MotorDynamicsLab/LDOVoron2/blob/main/STLs/exhaust_cover.stl) with the stock [exhaust grill](https://github.com/VoronDesign/Voron-2/blob/Voron2.4/STLs/Exhaust_Filter/exhaust_filter_grill.stl) to seal the back panel.
* **Steppy Keychain** - Last but not least, your kit comes with the [Steppy mascot](https://github.com/LDOMotors/steppy) keychain kit; you will need these printable parts.
* **Purge Bucket** - Starting from Rev. B, our kit includes a brass brush which you can convert into an automated nozzle scrubber using this [mod](https://github.com/VoronDesign/VoronUsers/tree/main/orphaned_mods/edwardyeeks/Decontaminator_Purge_Bucket_%26_Nozzle_Scrubber). Our build plate is slightly taller than standard, so modified sheet stop files can be printed [here](https://github.com/MotorDynamicsLab/LDOVoron2/tree/main/STLs/Purge%20Bucket).
