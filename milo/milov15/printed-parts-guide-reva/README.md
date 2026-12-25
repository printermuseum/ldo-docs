<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/milo/milov15/printed-parts-guide-reva from 2026-12-25. Text and pictures belong to LDO Motors.

# Printed Parts Guide (Milo V1.5) - LDO Documentation

Refer to the **Part Printing Guidelines** section of the official [assembly manual](https://millenniummachines.github.io/docs/milo_1.5/printing/print_guide/) for general print settings. For the latest parts files, visit the Milo V1.5 [Github repository](https://github.com/MillenniumMachines/Milo-v1.5) these file may not have been tested with the LDO kit.

**For the best experience it is recommended to print all of the part from the** [**LDO Repo**](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/PRINTED_PARTS.md) .

**Note:** Some parts in the LDO parts are not listed below, they are generally minor modifications to the heat insert hole sizes.

Refer to the following directions for LDO kit specific options:

## Colour Coding

* Purple - These are not optional and must be printed for our kit to work.
* Blue - These are optional parts/changes that improve fit, appearance, or quality of life.

## Printed Parts

* **Rear Skirt B** - This [custom inlet skirt](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Electronics%20Table/Rear%20Skirt%20B%20x1.stl) replaces the standard printed part. It fits better with the AC inlet provided in the kit.
* **Spindle Mount** - Kits sold in the EU come with a 80mm air cooled spindle, make sure to print the corresponding 80mm Spindle Mount. Check with your vendor whether a spindle is provided and what size it is.
* **FLY CDY Mainboard Mount** - This is an [LDO designed mount](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Electronics%20Table/Mainboard%20Mount%20x1_LDO.stl) for the FLY CDY V3 mainboard provided in the kit. It replaces the original printed part and allows for easy insertion of the SD card.
* **I/O Expansion Board Mount** - This is a [printed mount](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Electronics%20Table/IO%20Expander%20Mount%20%20x1_LDO.stl) for the LDO I/O expansion board included in the kit. The expansion board allows the mainboard to control the spindle VFD.
* **Power Supply Mount** - The LDO kit comes with the LMF350-UH series compact power supply. This power supply requires a different set of mounting brackets than the standard part. The brackets can be found [here](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Electronics%20Table/PSU%20Mounting%20Brackets%20%20x1_LDO.stl).
* **VFD 110v Mount**- Kits sold in the US with 110v VFD will require [this mount](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Electronics%20Table/VFD%20Mount%20110v.stl) inplace of the DIN rail which will require 2x M5 Heatset Inserts, 2x M5x16 screws for the VFD,  4x M5x10 screws and 4x M5 t-nuts/hammerhead.
* **Wago Mount**- This is a [printed mount](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Electronics%20Table/WAGO%20Mount%20x1_LDO.stl) to mount the WAGOs included in the kit.  This is used to connect the mains to the E-Stop and power supplies.

**LDO Handwheel** - This is an optional [handle wheel design](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Hand%20Wheels/%5Bv%5D%20Handwheel%20Body%20Knurled%20x2_LDO.stl) which features knurling and replaces the original handwheel design. There is also an [alternative design](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Hand%20Wheels/%5Bv%5D%20Handwheel%20Body%20x2_LDO.stl) with knurling omitted.

* **Drag Chain Parts**- These parts help prevent flop on the cable chain:
  1. **X Motor Mount**, This [part](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/X%20Axis%20STLs/X%20Axis%20Motor%20Mount%20x1_LDO.stl) features a small tab that prevents the X drag chain from flopping. It replaces the original X motor Mount
  2. **FMJ Z Chain Backer**, This [part](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Cable%20Chain%20Mounts/%5Ba%5D%20Z%20Axis%20Cable%20Chain%20Backer%20x1_LDO.stl) mounts on the FMJ plate. It also features anchor points for cable ties.
  3. **Z Drag Chain Mount B**, This [part](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Cable%20Chain%20Mounts/%5Ba%5D%20Z%20Drag%20Chain%20Mount%20B%20x1_LDO.stl) replaces the original Z Drag Chain Mount B, it helps prevent flopping.
* **Cable Management** - These optional parts help with cable management in the Milo:
  1. **Top Z Cable Anchor**, this [part](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Cable%20Chain%20Mounts/%5Ba%5D%20Z%20Top%20Cable%20Tie%20Anchor_LDO.stl) provides an anchor point for cable ties at the top of the main column.
  2. **Rear Cable Cover**, this [part](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Cable%20Chain%20Mounts/Rear%20Cable%20Cover%20x1_LDO.stl) helps hold down the X and Y cables onto the electronics table.

## Mods

The following mods are included in the standard LDO Milo V1.5 Kit. Follow the instructions below for printed parts used by these mods:

* **Long John Toolsetter** -  The [Long John Toolsetter](https://github.com/MillenniumMachines/Long-John-Toolsetter) is a low cost probe for setting tool height. LDO created a special version of the this toolsetter using a high accuracy optical microswitch. The printed housing for this probe can be found [here](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Toolsetter%20x1_LDO.stl). Remember to remove the printed support inside the cavity.
* **F.I.X.A.T.E.D** - The LDO kit comes standard with a fixture plate as part of the [FIXATED](https://github.com/MillenniumMachines/F.I.X.A.T.E.D) mod. The version included in the kit is the “continental breakfast”. Print this [part](https://github.com/MotorDynamicsLab/LDO-Milo-V1.5/blob/master/STLs/Minimill%20Main/Continental%20Breakfast%20Mount%20x2_LDO.stl) for attaching the plate to the X table.
* **FMJ Z Plates** - The Full Metal Jacket (FMJ) mod is a pair of machined plates that are used to rigidly hold together the Z column extrusions. The LDO kit includes this mod and therefore none of the printed main column plates and reinforcement brackets in [this directory](https://github.com/MillenniumMachines/Milo-v1.5/tree/main/STL%20Files/Minimill%20Main/Main%20Column) are needed. (You still need to print the Ballast Box and Ballast Cap)
