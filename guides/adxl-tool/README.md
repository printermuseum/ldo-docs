<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/guides/adxl-tool from 2026-12-25. Text and pictures belong to LDO Motors.

# LDO Input Shaper Toolkit for Klipper - LDO Documentation

The LDO input shaper toolkit provides all the necessary parts for performing Klipper input shaper calibration with minimal hassle. For detailed information regarding Klipper input shaper functionality see this [page](https://www.klipper3d.org/Measuring_Resonances.html). The toolkit contains an easy to mount PCB containing the ADXL345 accelerometer as well as a lightweight FFC ribbon cable and RPI connector board for easy connection between the accelerometer and your Raspberry Pi.

## Mounting

A small part can to be printed for mounting the accelerometer PCB onto various toolheads:

* [Mini Afterburner Mount](https://github.com/MotorDynamicsLab/InputShaperToolkit/blob/main/STLs/MiniAfterburnerADXLMount.stl) - for Voron 0.1
* [Afterburner Mount](https://github.com/MotorDynamicsLab/InputShaperToolkit/blob/main/STLs/AfterburnerADXLMount.stl) - for Afterburner (Voron 2.4, Trident, Switchwire)
* [Stealthburner Mount](https://github.com/VoronDesign/Voron-Stealthburner/blob/main/STLs/Stealthburner/ADXL345_Mounts/sb_adxl_mount_ldo_15mm_c_c.stl) - for Stealthburner (Voron 2.4, Trident, Switchwire)

If a compatible mount is not available, or if you want to design your own mount, please refer to the following drawing:

![](../../_files/adxl-tool/pcb-outline.png)

Alternatively, you may also choose to mount the accelerometer using double sided tape.

## Wiring

Wiring the input shaper tool is simple, and not intended to be wired permanently. First attach the FFC ribbon cable to each PCB: carefully pull up the black tab on the FFC connector, then insert the FFC ribbon cable and push the tab back in. Take care when pulling up the black tab! It is fragile and **will break** if pulled with excessive force. To make sure the polarity of the ribbon cable is correct, refer to the following picture:

Note: The ribbon cable is NOT to be run in cable chains and should be connected directly for input shaping and removed afterwards.

![](../../_files/adxl-tool/ffc-polarity.jpg)

Check that the blue side of the FFC cable is oriented correctly

Now install the smaller PCB onto your Raspberry Pi as follows:

![](../../_files/adxl-tool/rpi-mounting.jpg)

Mounting Orientation for Version 1 of the ADXL Pi PCB

![](../../_files/adxl-tool/adxl-mount2.jpg)

Mounting Orientation for Version 2 of the ADXL Pi PCB

 Version 2 (and up) of the Pi PCB integrates a screw terminal for the 5V Rail of on the Raspberry Pi. This screw terminal can be used to supply power to the Raspberry Pi instead the USB port (Micro on RPi3 and Type C on RPi4).

![](../../_files/input-shaper-kit/pi-zero-2w.jpg)

Mounting Orientation for Version 3 of the ADXL PCB on Pi Zero 2W

Version 3 provides access to pins 8 (GPIO), 10 (GPIO15) and GND via the JST port for serial interfaces. See Pinout diagram below:

![](../../_files/input-shaper-kit/adxl-circuit-diagram.jpeg)

ADXL PCB circuit diagram

The Picobilical kit toolhead integrates an ADXL chip on its toolhead PCB. Wiring is shown below.

![](../../_files/input-shaper-kit/picobilical-wiring.jpg)

## Software Installation

Before you can start running input shaper calibration, you need to install a few software packages on your Raspberry Pi. Refer to the [software installation](https://www.klipper3d.org/Measuring_Resonances.html#software-installation) section in the klipper input shaper documentation.

## Checking the Setup

To test everything works correctly, run the command `ACCELEROMETER_QUERY` in your klipper console. If everything is correct, you should see some measurements from the accelerometer on the console output.

## Calibration

The easiest way to perform calibration is to simply run the command `SHAPER_CALIBRATE` in your klipper console. Be sure to read the [corresponding section](https://www.klipper3d.org/Measuring_Resonances.html#input-shaper-auto-calibration) in klipper's documentation for more details and advanced commands and settings.

## Replacement Cables

The cables used in the LDO input shaper kit are standard FFC ribbon cables. If you wish to find replacement cables or make any modifications, the specs are: **FFC cable, 0.5mm pitch, B type, 8pin**. Use any length that is suitable, but take care not to use over 1200mm as signal integrity can degrade over long distances.
