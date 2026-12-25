<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron01/printed-part-guide-rev-a from 2026-12-25. Text and pictures belong to LDO Motors.

# Printed Parts Guide (V0.1 Kit Rev. A/B/C) - LDO Documentation

Since printed parts are NOT included with the kit, it is recommended get them from through the [Voron Print It Forward program](https://pif.voron.dev/) if you are unable to print them for yourself.  They will provide the essential parts for a very reasonable cost to get your printer working.

Refer to the **Part Printing Guidelines** section of official [assembly manual](https://github.com/VoronDesign/Voron-0/blob/Voron0.1/Manuals/Assembly_Manual_0.1.pdf) for general print settings. To obtain the most up to date printed parts files, visit the Voron [github repository](https://github.com/VoronDesign/Voron-0). Additionally, refer to the following directions for LDO kit specific options:

## Colour Coding

* Purple - These are not optional and must be printed for our kit to work.
* Blue - These are optional parts/changes that improve fit, appearance, or quality of life.

## Printed Parts

* **Panels** - All tophat panels have the standard 2mm nominal thickness (use standard tophat STLs). All other panels are 3mm nominal thickness (use the For\_3mm\_Panels\ STL files)
* **M2\_Nut\_Adapter** - This part can be omitted: our kit includes custom machined linear rail nuts, which replace these.
* **T8\_Nut\_Block** - Print the "18mmx24mmOD" Version.
* **Thumb\_Nut** - This part can be omitted, our kit includs 3 stainless steel thumb nuts (no, not the crappy wing nut kind).
* **Strain\_Relief\_Spacers** - Check the extruder motor you received in the kit, print the shorter (17mm) [spacer](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/STLs/Spacers/Strain_Relief_Spacer_36STH17_x2.stl) if you received LDO-36STH17 and longer (20mm) [spacer](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/STLs/Spacers/Strain_Relief_Spacer_36STH20_x2.stl) if you received LDO-36STH20.
* **Strain\_Relief** - A small mod by cmrny is available [here](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/STLs/Spacers/Strain_Relief_36STHxx.stl) that provides better support and strain relief for the toolhead cables.
* **Power\_Inlet** - Our kits ship with 1.2mm AC inlets (1.2mm refers to panel thickness). The standard STL is designed for 1.0mm, which will fit but is slightly loose, you can optionally print [this part](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/STLs/Power_Inlet) instead.
* **Toolhead** - Our kits ship with Phaetus® Dragonfly BMO as standard. However, check with your vendor on which hotend (if any) is actually shipped. The corresponding STLs are [here](https://github.com/VoronDesign/Voron-0/tree/Voron0.1/STLs/Toolheads/Mini_Afterburner/Dragonfly_BMO_Toolhead_DD).  Separate partially threaded M3x35 SHCS screws are included for mounting the toolhead.
* **No-drop nut mod** - This is a totally optional, but [highly recommened mod](https://github.com/VoronDesign/VoronUsers/tree/master/printer_mods/Zen3D/V0_1515_T-nut/). The mod provides a way to place and position nuts within aluminium extrusions securely.
* **Split Rear Panel** - Certain Rev C. and all later kits ship with a split rear panel. This allows for users to optionally have an open electronics compartment while keeping the the print chamber fully enclosed. To securely hold the bottom rear panel, remember to print an extra *3mm\_middle\_clip* (for a total of 10 instead of 9) and preload an extra nut in the same slot as the filament holder. See here for [concept image](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/Images/split_rear_panel_cad.png).
* **Detachable Spool Holder** - This [optional mod](https://github.com/MotorDynamicsLab/LDOVoron0/tree/main/STLs/Detachable_Spool_Holder) enables the arm of the spool holder to be completely detatched and installed in two orientations (extended or collapsed). The collapsed configuration allows easy storage and transportation.

## Other Notes

* After printing the *[a]\_Mid\_Body* Part of the toolhead, check the filament path and use the included 2mm drill bit to clean up this path as needed.

Happy Printing!
