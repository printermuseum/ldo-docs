<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voronsw/printed-part-guide-rev-c from 2026-12-25. Text and pictures belong to LDO Motors.

# Rev. C Printed Parts Guide (Voron Switchwire Kit) - LDO Documentation

Refer to the **Part Printing Guidelines** section of the official [assembly manual](https://github.com/VoronDesign/Voron-Switchwire/blob/master/Manuals/Assembly_Manual_SW.pdf) for general print settings. For the latest parts files, visit the Voron [GitHub repository](https://github.com/VoronDesign/Voron-Switchwire). If you do not have the means to print your own parts in ABS, the [Voron Print It Forward program](https://pif.voron.dev/) is a great option to obtain the parts at a very reasonable cost. If you do plan on printing the parts, refer to the following directions for LDO kit-specific options:

## Colour Coding

* 🟣 **Purple** - These are not optional and must be printed for our kit to work.
* 🔵 **Blue** - These are optional parts/changes that improve fit, appearance, or quality of life.
* 🟢 **Green** - These parts are already provided in our kit (or replaced by included hardware) and can be omitted.

## Main Printed Parts

* 🟣 **Cable Chain Parts** - Our cable chains use the same 2-hole configuration as igus cable chains. When printing parts that interface with cable chains, always use the ***igus*** version instead of ***generic*** (e.g. *z\_bearing\_block\_right\_igus* instead of *z\_bearing\_block\_right\_generic*).
* 🟣 **grill\_rear\_left** - Our kits ship with 1.2mm AC inlets with integrated switches. We recommend printing [this part](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/main/STLs/Grills/grill_rear_left.stl) instead of the original *grill\_rear\_left* or *grill\_rear\_left\_filtered*.
* 🔵 **3030\_wire\_clip** - We recommend printing about 6-9 of these [clips](https://github.com/VoronDesign/Voron-Switchwire/blob/master/STL/Electronics/3030_wire_clip.stl), which come in handy for cable management.
* 🟢 **foot\_tpu** - Rubber compressor feet are provided in the kit; no need to print this [part](https://github.com/VoronDesign/Voron-Switchwire/blob/master/STL/foot_tpu_x4.stl).
* 🔵 **heatbed\_terminals\_cover** - We designed an [alternative part](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/main/STLs/heatbed_terminal_cover.stl) that allows heatbed cables to extend both backwards and sideways.
* 🟣 **y\_belt\_anchor** - Our printer will use sensorless Y homing; print the [*y\_belt\_anchor\_sensorless*](https://github.com/VoronDesign/Voron-Switchwire/blob/master/STL/Gantry/Y_Axis/y_belt_anchor_sensorless.stl) file instead of the normal *y\_belt\_anchor*.
* 🔵 **Counterweight Wheel** - Print this optional [wheel](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/main/STLs/counterweight_wheel.stl) and fit it over your counterweight idler bearings to help prevent the kevlar cable from slipping off.
* 🟣 **WAGO Mount** - Our kit includes 3 WAGO terminals for wiring mains wires. Print this [mount](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/wago_221-413_3x3_vertical_mount.stl) to fix the WAGOs onto an extrusion (use 2 M5x10 screws).
* 🟣 **Controller Mount** - Our kit ships with the Bigtreetech SKR mini E3; the corresponding PCB mount is [skr\_mini\_e3\_mount](https://github.com/VoronDesign/Voron-Switchwire/blob/master/STL/Electronics/skr_mini_e3_mount.stl).
* 🟣 **5V PSU Mount** - Our kit requires the 5V switching power supply to be mounted vertically; a custom mount for this purpose can be found [here](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/rs25_vertical_mount.stl).
* 🟣 **24V PFC Mount** - EU users may receive the LMF350-23B24UH slim power supply; a mount for this power supply can be found [here](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/lmf350-23b24uh_mount.stl). All other users should use the standard 24V power supply mount parts [here](https://github.com/VoronDesign/Voron-Switchwire/blob/master/STL/Electronics/PS_2020_Mount_x2.stl) and [here](https://github.com/VoronDesign/Voron-Switchwire/blob/master/STL/Electronics/PS_3030_Mount_x2.stl).
* 🟣 **LED Splitter Mount** - Our kits ship with LED strips and an LED splitter PCB. Print this [part](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/main/STLs/led_pcb_mount.stl) to mount the splitter PCB to the side panel.

## Stealthburner Toolhead

Rev.C kits are designed to work with [Voron Stealthburner](https://github.com/VoronDesign/Voron-Stealthburner) toolheads. The kit also includes the [Nitehawk toolboard](../../../toolboard/nitehawk-sb/index.html) for easy wiring. Follow the instructions below to ensure you print the correct parts for this kit:

* 🟣 **Stealthburner** - This kit works with a full Voron Stealthburner [toolhead](https://github.com/VoronDesign/Voron-Stealthburner/tree/main/STLs/Stealthburner). Also bundled is the E3D® Voron Revo. However, check with your vendor on which hotend (if any) is actually shipped. Make sure to use the Voron Revo printhead [here](https://github.com/VoronDesign/Voron-Stealthburner/tree/main/STLs/Stealthburner/Printheads/revo_voron).
* 🟣 **Clockwork 2** - This kit ships with parts to build a standard Clockwork 2 extruder. Parts for the Clockwork 2 are found [here](https://github.com/VoronDesign/Voron-Stealthburner/tree/main/STLs/Clockwork2.5).
* 🟣 **Nitehawk Toolboard** - Our kit includes the Nitehawk toolboard, which will work with standard Clockwork 2 parts (or Galileo 2 if you purchased this mod). In particular, you will need the [PCB spacer](https://github.com/VoronDesign/Voron-Hardware/blob/master/Stealthburner_Toolhead_PCB/STLs/pcb_spacer.stl) and the [toolhead cover](https://github.com/VoronDesign/Voron-Hardware/blob/master/Stealthburner_Toolhead_PCB/STLs/cable_cover_pcb_with_thermistor.stl).
* 🟣 **USB Adapter Mount** - The USB adapter works in conjunction with the Nitehawk toolboard. This [part](https://github.com/MotorDynamicsLab/Nitehawk-SB/blob/master/STLs/usb_adapter_mount.stl) works as the mount for the USB adapter. Use 3 M3x10 SHCS screws to install the cover onto the base - the screws thread directly into the plastic.

## Touch Panel

Our kits now ship with BigTreeTech 4.3" touch panels. Follow the instructions below to ensure you print the correct parts for this kit:

* 🟣 **Grill Front Left** - The front left grill has been modified to mount the touch panel. The part can be obtained [here](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/Grills/grill_front_left_for_touch_panel.stl).
* 🟣 **Grill Mid Section** - This modified [front mid-section grill](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/Grills/front_grill_midsection.stl) removes the old 12864 LCD mount feature. An optional [insert](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/Grills/front_grill_logo_insert.stl) can also be printed and fits into the middle of the grill.
* 🟣 **Touch Panel Case** - The touch panel case consists of three parts: the [case](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/TouchPanel/touch_panel_case.stl), the [mounting plate](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/TouchPanel/touch_panel_mounting_plate.stl), and the [button cap](https://github.com/MotorDynamicsLab/LDOVoronSW/blob/s1/STLs/TouchPanel/button_cap.stl).
* 🔵 **Steppy Keychain** - Last but not least, your kit comes with the [Steppy mascot](https://github.com/LDOMotors/steppy) keychain kit; you will need these printable parts.
