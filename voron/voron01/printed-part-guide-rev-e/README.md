<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron01/printed-part-guide-rev-e from 2026-12-25. Text and pictures belong to LDO Motors.

# Printed Parts Guide (V0-S1 Kit Rev. E) - LDO Documentation

Since printed parts are NOT included with the kit, it is recommended to get them through the [Voron Print It Forward program](https://pif.voron.dev/) if you are unable to print them for yourself.  They will provide the essential parts for a very reasonable cost to get your printer working.

Refer to the **Part Printing Guidelines** section of the official [assembly manual](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/Manuals/Assembly_Manual_0.1.pdf) for general print settings. To obtain the most up-to-date printed parts files, visit the Voron [GitHub repository](https://github.com/VoronDesign/Voron-0). Additionally, refer to the following directions for LDO kit-specific options:

## Colour Coding

* 🟣 **Purple** - These are not optional and must be printed for our kit to work.
* 🔵 **Blue** - These are optional parts/changes that improve fit, appearance, or quality of life.
* 🟢 **Green** - These parts are already provided in our kit (or replaced by included hardware) and can be omitted.

## Printed Parts

* 🟣 **Panels** - All tophat panels have the standard 2mm nominal thickness (use standard tophat STLs). All other panels are 3mm nominal thickness (use the For\_3mm\_Panels\ STL files).
* 🟢 **M2\_Nut\_Adapter** - This part can be omitted: our kit includes custom machined linear rail nuts, which replace these.
* 🟣 **Kirigami** - Our included Kirigami sub-kit includes WAGO terminals and a Neopixel front panel. Print the [breakout mount](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Kirigami/Kirigami_LDO_Breakout_Mount.stl), the [stealth bed front](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Kirigami/Stealth_Bed_Main_Body.stl), and [diffuser](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Kirigami/%5Bc%5D_Stealth_Bed_Diffuser.stl) (courtesy of MapleLeafMakers). You also need the [chain mount](https://github.com/christophmuellerorg/voron_0_kirigami_bed/blob/master/STL/VORON%20v0.0_v0.1_legacy_chain_mount.stl) and [nut block](https://github.com/christophmuellerorg/voron_0_kirigami_bed/blob/master/STL/VORON_v0.0-v0.1_stealth_nut_block.stl) from the original Kirigami repository.
* 🟢 **Thumb\_Nut** - This part can be omitted; our kit includes 3 stainless steel thumb nuts (no, not the crappy wing nut kind).
* 🟣 **Picobilical** - The Picobilical requires two printed parts: the [frame cover](https://github.com/MotorDynamicsLab/LDO-Picobilical/blob/master/STLs/frame_cover_plate.stl) and [toolhead spacer](https://github.com/MotorDynamicsLab/LDO-Picobilical/blob/master/STLs/toolhead_spacer.stl). Strain relief parts in the original toolhead folder are no longer needed ([Strain\_Relief\_Body](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/STLs/Toolheads/Mini_Afterburner/Strain_Relief_Body_x1.STL) and [Strain\_Relief\_Spacers](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/STLs/Toolheads/Mini_Afterburner/Strain_Relief_Spacers_x2.STL)).
* 🟣 **Electronics** - Our kit ships with the Bigtreetech SKR Pico mainboard; print a [Raspberry Pi mount](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/STLs/Raspberry_Pi_3b_Mount_x1.stl) to mount this PCB. If you bought our kit with a Raspberry Pi Zero 2W, it will come with a USB expander; the mount for that PCB is available [here](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/RPi_Zero_USB_Expander_Mount.stl).
* 🔵 **Power\_Inlet** - Our kits ship with 1.2mm AC inlets (1.2mm refers to panel thickness). The standard STL is designed for 1.0mm, which will fit but is slightly loose; you can optionally print [this part](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/STLs/Power_Inlet) instead.
* 🔵 **Mornsun\_PSU\_Cover** - Our kits ship with a Mornsun PSU, and we highly recommend using this [terminal cover](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Mornsun_PSU_Cover/Mornsun%20PSU%20Cover.stl) to prevent accidental electrical shocks.
* 🟣 **Toolhead** - Our kits ship with E3D Revo Voron™ as standard. However, check with your vendor on which hotend (if any) is actually shipped. The corresponding STLs are [here](https://github.com/VoronDesign/Voron-0/tree/Voron0.1/STLs/Toolheads/Mini_Afterburner/Revo_Voron_Toolhead_DD).  Separate partially threaded M3x35 SHCS screws are included for mounting the toolhead.
* 🔵 **No-drop nut mod** - This is a totally optional but [highly recommended mod](https://github.com/VoronDesign/VoronUsers/tree/master/printer_mods/Zen3D/V0_1515_T-nut/). The mod provides a way to place and position nuts within aluminium extrusions securely.
* 🔵 **Slide-in nuts** - Our kit now includes about 100 slide-in M3 nuts; they work with these [printed supports](https://github.com/MotorDynamicsLab/LDOVoron0/blob/main/STLs/Slide_In_Nut_Support.stl). Use them when you forget a preload or need to install a new mod. Check out how to use them in this [video](https://www.youtube.com/watch?v=l7EtO3c_hXk).
* 🔵 **Split Rear Panel** - Our kits ship with a split rear panel. This allows users to optionally have an open electronics compartment while keeping the print chamber fully enclosed. To securely hold the bottom rear panel, remember to print an extra *3mm\_middle\_clip* (for a total of 10 instead of 9) and preload an extra nut in the same slot as the filament holder. See here for [concept image](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/Images/split_rear_panel_cad.png).
* 🔵 **Detachable Spool Holder** - This [optional mod](https://github.com/MotorDynamicsLab/LDOVoron0/tree/main/STLs/Detachable_Spool_Holder) enables the arm of the spool holder to be completely detached and installed in two orientations (extended or collapsed). The collapsed configuration allows easy storage and transportation.
* 🔵 **Bottom Fan Panel** - This is another [optional mod](https://github.com/MotorDynamicsLab/LDOVoron0/tree/main/STLs/Bottom_Fan_Panel) that seals the bottom gap of the electronics compartment and allows for a 3006 or 3010 fan to be installed for cooling.
* 🔵 **Kirigami Bed Spacers** - To ensure that the heated bed is correctly positioned on the Kirigami, these [spacers](https://github.com/stvptrsn/Voron_Stuff/blob/main/Voron_0/Kirigami/Kirigami_Bed_Spacer.stl) designed by Steve can be used.

## Other Notes

* After printing the *[a]\_Mid\_Body* part of the toolhead, check the filament path and use the included 2mm drill bit to clean up this path as needed.

Happy Printing!
