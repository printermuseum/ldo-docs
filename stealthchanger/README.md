<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/stealthchanger from 2026-12-25. Text and pictures belong to LDO Motors.

# StealthChanger - LDO Documentation

Welcome to the LDO StealthChanger Kit! Made in close cooperation with the team at [DraftShift Design](https://github.com/DraftShift).

![stealthchanger-sub-kits.jpg](../_files/stealthchanger/stealthchanger-sub-kits.jpg)

## Sub-Kits

The LDO StealthChanger kit is designed as three seperate sub-kits, and can be purchased seperately as needed.

### StealthChanger Base Kit

The **Base Kit** includes the core components required to convert a Voron 2.4 into a toolchanging system. Key components of this kit include:

* **The CNC Shuttle** is a precision-machined version of the StealthChanger shuttle. This part replaces the standard X-carriage printed part on the Voron 2.4 and serves as the backbone of the toolchanging mechanism.
* [**Nitehawk Hexa**](../toolboard/nitehawk-hexa/index.html) is a 6+1 port USB adapter that allows the user to effortlessly wire 6 USB toolheads in a single printer. Traditionally, connecting multiple USB toolboards required a combination of power splitters, USB hubs, and individual USB adapter boards. The Hexa consolidates all of that into a single, plug-and-play board.
* **The Sexball probe** (based on Hartk's original [Sexbolt mod](https://mods.vorondesign.com/details/t1DBVlcUBbdEK6habEsVzg)) is a special probe that enables automatic offset calibration between the toolheads. This probe helps to accurately measure the X, Y, and Z offsets of each tool, ensuring consistent nozzle positioning during tool changes.

A power supply is **not** provided in this kit. The addition of multiple toolheads increases overall power consumption: you may need to upgrade to a higher-capacity power supply depending on your configuration.

### StealthChanger Tool & Dock Kit

The Tool & Dock kit contains many essential parts to build the toolhead and docking system for the Stealthchanger system. Due to the huge list (and growing) of toolheads that are compatible with Stealthchanger, this kit only contains essential components. You may need to purchase extra parts outside of this kit to complete your toolhead of choice. Key components of this kit include:

* **Backplate Pins** included in the kit are installed in printed backplates, which install on the backs of toolheads and interface with the CNC Shuttle. Two types are included: 4x12 and 4x13. These two types of pins can be mixed and matched and allow users to tweak the fitment between the backplate and shuttle.
* **Fasteners and Hardware**, a wide variety of fasteners and hardware (including magnets) are included for the Docking system and various toolheads.
* [**Nitehawk-36 toolboard**](https://docs.ldomotors.com/en/Toolboard/nitehawk-36), contained in this kit is a custom edition Nitehawk-36 kit which omits the USB Adapter PCB (Nitehawk Hexa is used in its place) and has a shorter length umbilical cable.
* **Fans**, a 2510 axial fan and two high performance 4010 blower fans are included. This fan combination is ideal for toolheads such as Anthead, Yavoth, and Xol.
* [**OptoTap PCB**](https://github.com/VoronDesign/Voron-Tap/tree/main/OptoTap), is included along with necessary cables. This is required for the integrated tap functionality of the Stealthchanger system.
* **RGB**, two types of RGB leds are included: the traditional 9x9 RGBW Mini Button PCB (used in Stealthburners, Dragonburner, Yavoth, Anthead, etc. ) and [Sequin](https://www.adafruit.com/product/1758?srsltid=AfmBOoqk0qTxKHg1eMIXYcvCuCyWhqboSw85a2ow36nCtxj8q0ui5PgA) style RGB (used in Xol)
* **Custom Spring Steel Blocker**, custom silicone overmoled spring steel blockers are included. This replaces the original Stealthchanger [blocker](https://github.com/DraftShift/ModularDock/tree/main/STLs/Blockers) that required messy manual silicon RTV molding.
* **Cable Management**, A number of parts included are used for cable management, including bowden tubing, cable glands (M12 strain relief type), and spring steel backers designed to work with [N3MI-DG](https://github.com/N3MI-DG)'s [backplate mod](https://github.com/DraftShift/CableManagement/tree/main/UserMods/N3MI-DG/Umbilical_plates_V2) (highly recommended for managing the umbilical cables).

Parts in this kit builds a single toolhead and dock, multiple kits can be purchased depending on the number of toolheads needed. Extruders & hotends are **not** included in the kit to allow users to choose their own preferred extruder and hotend combo.

### StealthChanger Tophat & Doorbuffer Kit

Tophat & Doorbuffer Kit, this sub-kit contains parts to build the Tophat, CrossBar (with or without the doorbuffer). The [Stealthchanger Tophat](https://github.com/DraftShift/Tophat) is an extrusion frame tophat that is recommended for increasing the height of the printer. The extra overhead provides extra space for parked toolhead umbilicals. The Cross-beam is an extrusion beam that can be used to rigidly hold the toolhead docks. Key components of this kit include:

* **Extrusions**, for the Tophat and cross-beam.
* **Fasteners and hardware**, for the Tophat and [Doorbuffer](https://github.com/DraftShift/DoorBuffer).
* **Panels,** for the sides of the tophat (reuse your current top panel)

The Frame kit currently comes in two sizes: 300 and 350, corresponding to their respective Voron 2.4 printer sizes.

## Links and Guides

* An [LDO guide for planning and printing](planning-guide/index.html) for Stealthchanger, recommended for newcomers to the system.
* DraftShiftDesign server on Discord：<https://discord.gg/jntPsPvJ>
* Official StealthChanger [github](https://github.com/DraftShift/StealthChanger) and their [wiki guide](https://github.com/DraftShift/StealthChanger/wiki).

## Where to buy

#### **USA**

* Fabreeko,[https://www.fabreeko.com](https://www.fabreeko.com/collections/ldo)
* West3D, [https://west3d.com](https://west3d.com/collections/ldo-motors)
* KB3D, [https://kb-3d.com](https://kb-3d.com/)
* MatterHackers, [https://www.matterhackers.com](https://www.matterhackers.com/s/store?q=LDO)

#### **UK**

* One Two Enterprises Ltd, [https://www.onetwo3d.co.uk](https://www.onetwo3d.co.uk/?s=LDO&post_type=product)
* 123-3D, <https://www.123-3d.co.uk/>

#### **Australia**

* DREMC, [https://store.dremc.com.au/](https://store.dremc.com.au/collections/vendors?q=LDO)

#### **Europe**

* Hungary, Zen3D Laboratories Ltd, <https://shop.zen3d.eu/toolchanger-parts>
* Netherlands, Levendigs [https://levendigs.com](https://levendigs.com/collections/vendors?q=LDO%20Motors)
* Germany, 3D Partner, <https://partner-3d.de/>
* France, MyRigs, [www.myrigs3d.com](https://www.myrigs3d.com/)

#### **Canada**

* 3DLabTech, [https://www.3dlabtech.ca](https://www.3dlabtech.ca/?s=LDO&post_type=product)
