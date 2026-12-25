<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron02/printed-part-guide-rev-a from 2026-12-25. Text and pictures belong to LDO Motors.

# Printed Parts Guide (V0.2-S1 Kit Rev. A) - LDO Documentation

Since printed parts are NOT included with the kit, we recommend taking advantage of the [Voron Print It Forward program](https://pif.voron.dev/) if you are unable to print them for yourself.  They will provide the essential parts for a very reasonable cost to get your printer working.

Refer to the **Part Printing Guidelines** section of the official [assembly manual](https://github.com/VoronDesign/Voron-0/blob/Voron0.2/Manuals/VORON_V0.2_Assembly_Manual.pdf) for general print settings. To obtain the most up-to-date printed parts files, visit the Voron [GitHub repository](https://github.com/VoronDesign/Voron-0/tree/Voron0.2/STLs). Additionally, refer to the following directions for LDO kit-specific options:

## Colour Coding

* 🟣 **Purple** - These are not optional and must be printed for our kit to work.
* 🔵 **Blue** - These are optional parts/changes that improve fit, appearance, or quality of life.
* 🟢 **Green** - These parts are already provided in our kit (or replaced by included hardware) and can be omitted.

## Printed Parts

* 🟢 **M2\_Nut\_Adapter** - This part can be omitted: our kit includes custom machined linear rail nuts, which replace these.
* 🟣 **Kirigami** - Our included Kirigami sub-kit includes WAGO terminals and a Neopixel front panel. Print the [breakout mount](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Kirigami/Kirigami_LDO_Breakout_Mount.stl), the [stealth bed front](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Kirigami/Stealth_Bed_Main_Body.stl), and [diffuser](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Kirigami/%5Bc%5D_Stealth_Bed_Diffuser.stl) (courtesy of MapleLeafMakers). You also need the printed parts from the original [Kirigami repository](https://github.com/christophmuellerorg/voron_0_kirigami_bed/tree/master) for V0.2.
* 🟢 **Thumb\_Nut** - This part can be omitted; our kit includes 3 stainless steel thumb nuts.
* 🟣 **Picobilical** - The Picobilical requires two printed parts: the [frame cover](https://github.com/MotorDynamicsLab/LDO-Picobilical/blob/master/STLs/frame_cover_plate.stl) and [toolhead spacer](https://github.com/MotorDynamicsLab/LDO-Picobilical/blob/master/STLs/toolhead_spacer_v02.stl). Strain relief parts in the original toolhead folder are no longer needed ([Strain\_Relief\_Body](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/STLs/Toolheads/Mini_Afterburner/Strain_Relief_Body_x1.STL) and [Strain\_Relief\_Spacers](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/STLs/Toolheads/Mini_Afterburner/Strain_Relief_Spacers_x2.STL)).
* 🟣 **Electronics** - Our kit ships with the Bigtreetech SKR Pico mainboard; print a [Raspberry Pi mount](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/STLs/Raspberry_Pi_3b_Mount_x1.stl) to mount this PCB. If you bought our kit with a Raspberry Pi Zero 2W, it will come with a USB expander; the mount for that PCB is available [here](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/STLs/RPi_Zero_USB_Expander_Mount).
* 🔵 **Power\_Inlet** - Our kits ship with 1.2mm AC inlets (1.2mm refers to panel thickness). The standard STL is designed for 1.0mm, which will fit but is slightly loose; you can optionally print [this part](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/STLs/Power_Inlet) instead.
* 🔵 **Mornsun\_PSU\_Cover** - Our kits ship with a Mornsun PSU, and we highly recommend using this [terminal cover](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/STLs/Mornsun_PSU_Cover) to prevent accidental electrical shocks.
* 🟣 **Toolhead** - Our kits ship with E3D Revo Voron™ as standard. However, check with your vendor on which hotend (if any) is actually shipped. The corresponding STLs are [here](https://github.com/VoronDesign/Voron-0/blob/Voron0.2/STLs/Toolheads/Hotend_Mounts/Fan_Saver/%5Ba%5D_FS_Hotend_Mount_Revo_Voron.stl).
* 🔵 **No-drop nut mod** - This is a totally optional but [highly recommended mod](https://github.com/VoronDesign/VoronUsers/tree/master/printer_mods/Zen3D/V0_1515_T-nut/). The mod helps position hex nuts within aluminium extrusions and prevents them from sliding around freely.
* 🔵 **Slide-in nuts** - Our kit now includes about 100 slide-in M3 nuts; they work with these [printed supports](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/STLs/Slide_In_Nut_Support). Use them when you forget a preload or need to install a new mod. Check out how to use them in this [video](https://www.youtube.com/watch?v=l7EtO3c_hXk).
* 🔵 **Detachable Spool Holder** - This [optional mod](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/STLs/Detachable_Spool_Holder) enables the arm of the spool holder to be completely detached and installed in two orientations (extended or collapsed). The collapsed configuration allows easy storage and transportation.
* 🔵 **Kirigami Bed Spacers** - To ensure that the heated bed is correctly positioned on the Kirigami, these [spacers](https://github.com/stvptrsn/Voron_Stuff/blob/main/Voron_0/Kirigami/Kirigami_Bed_Spacer.stl) designed by Steve can be used.

## Pre-arranged Slicer Plates

For your convenience, we now provide pre-arranged slicer plates. These plates contain all the parts you need to build a printer from an LDO kit. All plates fit within a 250x250mm print space. Check out the plates [here](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/STLs/Preset_Print_Plates).
