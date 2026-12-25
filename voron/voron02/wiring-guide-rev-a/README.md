<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/voron/voron02/wiring-guide-rev-a from 2026-12-25. Text and pictures belong to LDO Motors.

# LDO V0.2-S1 Kit Wiring Guide (Rev. A+) - LDO Documentation

This guide contains directions for wiring up a Voron 0.2-S1 using the pre-made cables included in the LDO kit. **Important!** Mains wiring should only be performed by certified personnel trained in local regulations and safety standards. If during any step of this guide, you find the images to be unclear, you can always view the high resolution source files [here](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/Images/WiringGuide).

## Wiring The Kirigami Bed

The V0.2-S1 kit includes a Kirigami bed mount as well as necessary cables to conveniently install or remove the heated bed. The Kirigami kit also includes a neopixel front light that provides controllable RGB lighting. Follow the guide [here](../../voron01/kirigami-guide/index.html#kirigami-wiring) for wiring up the Kirigami heated bed.

## Wiring the Picobilical Toolhead PCB

The toolhead can be wired up as soon as you finish assembling it. The following diagram shows the approximate wiring path you can use for routing each of the toolhead components.

* Note the labelled ADXL port - this port is used for input shaping but should be left unplugged except for when you need to perform [input shaper tuning](../../../guides/adxl-tool/index.html).
* If you find the E motor cable to be too long: make sure that the motor wire is oriented upwards, the motor can then be wrapped around from the left or right side of the motor body before being plugged in.
* The X-STOP port is used for the V0.1 toolhead. V0.2 uses sensorless homing and therefore this port is not connected in the build.
* The 14pin umbilical cable can be plugged in at the very end of the printer build. It can also be unplugged any time you need to perform maintenance on the toolhead. But make sure to **unpower the printer** first!

![](../../../_files/v0s1-wire-guide/picobilical-toolhead-mapping.png)

## Wiring The Deck Panel

### Preparing The AC Inlet

Your kit should include a pre-wired AC inlet. Double check that the wiring correct, the final layout should be as follows:

![inlet-layout.png](../../../_files/v01-wire-guide/inlet-layout.png)

Take the inlet cable included in the kit and attach the wires using the above layout as reference. When wired correctly, your live wire will be protected by a fuse, and the switch on the front side of the inlet will operate correctly (lights up when switched on).

![inlet-plugged.jpg](../../../_files/v0s1-wire-guide/inlet-plugged.jpg)

### Preparing the Power Supply

Your kit includes a compact 24V 200W power supply unit. Check for a switch on the side of the power supply to select between 115V or 230V. **Flick the switch to the correct value** before powering it on! Failing to do so can destroy the power supply! If you received a power supply with Power Factor Correction (PFC, model #LMF200-23B24), then there is no switch to worry about.

![psu-switch.jpg](../../../_files/v0s1-wire-guide/psu-switch.jpg)

### Placing the Power Supply

Add a few strips of VHB tape to the underside of the 24V power supply. Place the power supply and wire duct in the location shown below while keeping mind of these points:

* Make sure to leave a small gap of about 20mm between the front extrusion and the deck panel - this is to provide clearance for a display.
* You still need leave a small gap of 5mm between the Z motor and Power Supply so that cables can be run between them.
* There will not be enough space for the wire duct to be placed between the power supply and Z motor, so you need to cut two 9cm segments and trim them diagonally at the ends as shown in the photo.

[/v0s1-wire-guide/s01-mapping.png](../../../_files/v0s1-wire-guide/s01-mapping.png)

### Mains Wiring

We will now connect the AC inlet to the 24V power supply. Refer to the following diagram and table:

| **Name** | **Cable Label** | **Cable Colour** | **PSU Terminal** |
| --- | --- | --- | --- |
| Live | L | Brown | AC(L) |
| Neutral | N | Blue | AC(N) |
| Earth | PE | Green & Yellow | ⏚ |

[/v0s1-wire-guide/s02-mapping.png](../../../_files/v0s1-wire-guide/s02-mapping.png)

After finishing, check your work by comparing it with the high resolution photo [here](https://github.com/MotorDynamicsLab/LDOVoron0/blob/v02/Images/WiringGuide/v02/s02_ac_wiring.jpg).

[/v0s1-wire-guide/s02-ac-wiring.jpg](../../../_files/v0s1-wire-guide/s02-ac-wiring.jpg)

### Check Point #1

Before moving on to the next step, let us check the mains wiring. Incorrect wiring of AC/mains can be dangerous - therefore, always **double check** your work, and then **triple check** it once more:

1. Remember to check everything without the power cable plugged into the inlet!
2. Use the multimeter to check continuity between Live, Neutral, Earth - they should ***not be shorted*** with each other.
3. Check again that the power supply voltage input switch (if applicable) is set to the correct value: 115V vs 230V
4. After checking all of the above, plug in the power cable and switch on the inlet: The power supply should turn on and it's LED should light up.
5. Switch off the inlet and remove the plug, we can now move on to the next step.

### Finishing Off Below Deck Wiring

In this step, we will finish wiring and routing the remaining cables below the deck panel. Follow the diagram below to route the cables.

[/v0s1-wire-guide/s04-mapping-v02.png](../../../_files/v0s1-wire-guide/s04-mapping-v02.png)

Pay close attention to the polarity of the 24V power cables - ***incorrect polarity can damage your PCBs.*** Compare your work with the close up below:

![](../../../_files/v0s1-wire-guide/24v-psu-closeup.jpg)

The heatbed cables can be alternatively routed from the right side of the stepper motor. As shown in the photo below.

[/v0s1-wire-guide/s04-deck-z-out.jpg](../../../_files/v0s1-wire-guide/s04-deck-z-out.jpg)

Once you are done, cover up the wire ducts. Now you have completed the deck panel wiring!

[/v0s1-wire-guide/s05-underdeck-finish.jpg](../../../_files/v0s1-wire-guide/s05-underdeck-finish.jpg)

## Wiring the back Panel

### Preparing the SKR Pico

The SKR Pico has the same hole pattern as a full size Raspberry Pi, so use the printed Raspberry Pi mount on the Pico.

* V0.2 uses [sensorless homing](https://docs.vorondesign.com/community/howto/clee/sensorless_xy_homing.html) on its XY axis, as such we need to add a jumper to the X-*DIAG* and *Y-DIAG* headers (shown below with green jumpers).
* It is also good practice to mark the positive terminals on the PCB with red markers - this might help you avoid any polarity mistakes later when making connections.
* Note the 2 pin circled in red - this is the USB power jumper. it should **not** be populated with a jumper.

![](../../../_files/v0s1-wire-guide/skr-pico-prep.jpg)

### Preparing the Raspberry Pi

If your kit includes a Raspberry Pi Zero 2W, it will have come with a USB expander PCB. Print [this mount](https://github.com/MotorDynamicsLab/LDOVoron01/blob/main/STLs/RPi_Zero_USB_Expander_Mount.stl) designed specfically for the USB expander, there are two holes which accept M2x10 self tapping screws and two others that are screwed in using the brass standoffs (remove the nuts underneath).

Install the Raspberry Pi onto the USB expander using the four M2.5x4 screws provided - the Rpi will automatically be connected to the USB expander via pogo pins.

Stick the provided copper heatsink onto the main processor. Finally, add the input shaper pi hat to the Raspberry Pi header. Note that the positive power terminal on the pi hat is marked red.

![](../../../_files/v0s1-wire-guide/rpi-z2w-prep.jpg)

### Preparing the Picobilical

The Picobilical Frame PCB has an RP2040 microcontroller that should be pre-flashed with klipper firmware. If your picobilical was not flashed, or needs to be re-flashed with newer firmware, check [here](../picobilical/index.html#compiling-and-uploading-firmware).

* Install the fan voltage jumpers corresponding to the rated voltage of your hotend (HEF) and part fans (PCF). In the photo shown below, the hotend fan is set to 5V while the part fan is set to 24V.  These kits comes with a 24v hotend fan, so set the hotend fan to 24v.  Please double check the sticker on the fan to make sure you have a 24v fan otherwise it will damage the fan.
* Note the 2 pin header circled in red - it should **not** be populated with a jumper unless you neeed to flash the board using the UF2 bootloader mode.

![picobilical-hef-5v-usb-jumper-labelled.jpg](../../../_files/v0s1-wire-guide/picobilical-hef-5v-usb-jumper-labelled.jpg)

### PCB Placement

Now we can place the major components behind the back panel:

1. First take the remaining length of wire duct and place it in the center of the back panel. Note that the length of the wire duct is not long enough to span the entire height of the panel - this is on purpose, you want to leave some clearance at the top and bottom of the wire ducts.
2. Place the Raspberry Pi to the left of the wire duct. Note the clearances in the diagram below. If you have a full size Raspberry Pi rather than the Raspberry Pi Zero shown in the photo, make sure to orient the RPi so that the USB ports face downwards.
3. Place the SKR Pico to the right of the wire duct. Again, note the clearances in the diagram.

[/v0s1-wire-guide/s06-mapping.png](../../../_files/v0s1-wire-guide/s06-mapping.png)

### SKR Pico Connections #1

In this step we will start hooking up connections to the SKR Pico. We'll start by connecting the cables that were previously routed from the bottom. Check the port diagram of the SKR Pico [here](https://github.com/bigtreetech/SKR-Pico/blob/master/Hardware/BTT%20SKR%20Pico%20V1.0-PIN.pdf).

| Cable | **SKR Pico Port Name** | **Notes** |
| --- | --- | --- |
| BED TH | THB | The thermistor cable has no polarity |
| BED RGB | RGB | Check how to install the plastic housing [here](../../voron01/kirigami-guide/index.html#installing-the-connector-housing) |
| BED HEAT | HE | The bed heat cable has no polarity |
| 24V IN | POWER | Double check the polarity! Red is the positive side. |

[/v0s1-wire-guide/s07-mapping.png](../../../_files/v0s1-wire-guide/s07-mapping.png)

The result looks like this.

[/v0s1-wire-guide/s07-skr-wiring.jpg](../../../_files/v0s1-wire-guide/s07-skr-wiring.jpg)

### SKR Pico Connections #2

In this step, we will connect the stepper motors and the Z endstop to the SKR Pico. Refer to the table and diagram below.

| **Cable** | **SKR Pico Port Name** |
| --- | --- |
| A STEPPER | Y (STEPPER) |
| B STEPPER | X (STEPPER) |
| Z STEPPER | Z1 (STEPPER) |
| ENDSTOP Z | Z-STOP |

[/v0s1-wire-guide/s09-mapping-v02.png](../../../_files/v0s1-wire-guide/s09-mapping-v02.png)

The result looks like this.

[/vo2-s1/s09-endstops.jpg](../../../_files/vo2-s1/s09-endstops.jpg)

### Installing the Picobilical

In this step, we will install and connect the Picobilical Frame PCB. Before installing the Picobilical Frame PCB, we recommend connecting the cables first as the screw terminals are harder to access after the PCB is installed. It is also easier to check for polarity mistakes before the PCB is installed.

![picobilical-prewire.jpg](../../../_files/v0s1-wire-guide/picobilical-prewire.jpg)

With the cables pre-attached, install the Picobilical Frame PCB where the acrylic motor panel usually goes. Don't forget to print and install the PCB [cover plate](https://github.com/MotorDynamicsLab/LDO-Picobilical/blob/master/STLs/frame_cover_plate.stl)! Route the cables according to the diagram below.

[/vo2-s1/s10-mapping.png](../../../_files/vo2-s1/s10-mapping.png)

The result looks like this.

[/vo2-s1/s10-picobilical.jpg](../../../_files/vo2-s1/s10-picobilical.jpg)

### Installing The USB Cables

In this step we will, connect the USB data cables from the Picobilical and SKR Pico to the Raspberry Pi. We will also install the PCB fan.

* The USB cables for both PCBs can be plugged into any USB port of the Raspberry Pi.
* If you use a 24V fan, plug it directly into FAN3. If you are using a 5V fan (such as a Sunon 3006 fan), plug the negative fan pin into the FAN3 port and the positive fan pin into one of the 5V pins of the SKR Pico (the 5pin connector beside FAN1 has two 5V pins).
* If you have a 5V fan from an old LDO V0.1 kit, it will already have a split two connector setup that will work, no modifications needed!
* If you have a 5V from an LDO V0.1-S1 kit, you will have received a 3006 fan with short cables and pigtail cable that splits into two connectors.

[/vo2-s1/s12-mapping.png](../../../_files/vo2-s1/s12-mapping.png)

The result looks like this.

[/vo2-s1/s12-usb.jpg](../../../_files/vo2-s1/s12-usb.jpg)

### Installing the Filament Sensor Cable

In this step, we will connect the filament sensor cable to the SKR Pico. Refer to the diagram below.

[/v0s1-wire-guide/s13-mapping.jpg](../../../_files/v0s1-wire-guide/s13-mapping.jpg)

The result looks like this.

[/v0s1-wire-guide/s13-fs.jpg](../../../_files/v0s1-wire-guide/s13-fs.jpg)

### Finish Line

Congratulations! Insert the Umbilical cable from the Toolhead PCB to the Picobilical Frame PCB, cover up the wire duct, and now you are done!

[/v0s1-wire-guide/s14-final.jpg](../../../_files/v0s1-wire-guide/s14-final.jpg)

## Software Setup

Now that you have completed hardware wiring, it is time to move on to software setup. The following sections outline resources you can use to finish setting up software for your printer. Many of the instructions below are derived from the official Voron documentation site which you can visit [here](https://docs.vorondesign.com/build/software/).

### Raspberry Pi OS Setup

We first need to install an operating system onto your Raspberry Pi. The easiest way to do this is to use their [official imager](https://www.raspberrypi.com/software/).

1. Download and run the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Under **Advanced options**, enable SSH, set a username and password, and enter your WIFI info.
3. Under **Operating System** Choose **Raspberry Pi OS (other)** -> **Raspberry Pi OS Lite (32bit))**.
4. Insert the SD card provided in the kit and choose it under storage. Click **Write** and wait for the Imager to finish writing the data into the SD card.
5. Remove the SD card from your computer and insert it into the Raspberry Pi

### Remotely Accessing Your Raspberry Pi via SSH

Many of the following steps below require you to remotely run commands on your Raspberry Pi via SSH. If you are on Windows, [putty](https://www.putty.org/) is the goto tool. If you are on Mac OS, you can simply run ssh on your Terminal. For more info about remotely accessing your Raspberry Pi using SSH, read this [article](https://www.makeuseof.com/how-to-ssh-into-raspberry-pi-remote/).

### Klipper and Web Interface Setup

On your Raspberry Pi, you will need to install Raspberry Pi OS Lite, Klipper, and a web interface to manage your printer. The most popular options for a web interface are [Fluidd](https://docs.fluidd.xyz/) and [Mainsail](https://docs-os.mainsail.xyz/) - both are great options with similar controls, you can't go wrong picking either of them. To make installation a breeze, we recommend using KIAUH, which is a script that helps you install Klipper, Fluidd/Mainsail and any other dependancies that may be required.

1. Follow the instructions on the [KIAUH github page](https://github.com/th33xitus/kiauh).
2. Use KIAUH to install Klipper, then Moonraker, and finally Fluidd or Mainsail.

### SKR Pico and Picobilical Firmware Setup

Next, you need to install Klipper firmware onto your SKR Pico mainboard and Picobilical - this allows the main Klipper software on your Raspberry Pi to talk to and control your PCBs.

1. Follow the instructions on the Voron [docs site](https://docs.vorondesign.com/build/software/skrPico_klipper.html) to install Klipper Firmware to the SKR Pico.
2. Follow the instructions [here](../picobilical/index.html#uploading-firmware) to install Klipper firmware to the Picobilical. Note that your Picobilical probably already ships with Klipper firmware installed, but may be out of date.

With the klipper firmware installed on both of these PCBs we next need to determine their MCU paths - Klipper needs these paths in order to properly find each microcontroller.

1. Unplug the USB C connector on the Picobilical. Run `ls /dev/serial/by-id/` on your Raspberry Pi using SSH. You should see a string of text like `usb-Klipper_rp2040_12345678900DB0D8-if00`. Copy it for later use, make sure to record this as the MCU path of the SKR Pico
2. Plug the USB cable back into the Picobilical and unplug the SKR Pico. Run `ls /dev/serial/by-id/` once again. You should get another MCU path for the Picobilical. Copy it for later use.
3. Plug the USB cable back into the SKR Pico. Make sure you have both MCU paths available for later use. **DO NOT** mix up the MCU paths for the SKR Pico and Picobilical, doing so can result in unintented damage to your printer or mainboard.

### Klipper Configuration

With software and firmware both successfully installed. We can now move on to adding Klipper configuration files. These configuration files basically tell Klipper how our printer is wired. It also contains other useful data such as custom macros, tuning values and so on.

1. Open your printer's web interface by entering your Raspberry Pi's IP address in any browser. Initially, you will see an error message indicating a missing “printer.cfg” file.
2. If you followed our wiring guide, you can use our [pre-made configuration files](https://github.com/MotorDynamicsLab/LDOVoron0/tree/v02/Firmware). Download all the configuration files and upload them via the Mainsail/Fluidd web interface. In Mainsail, go to Machine (Wrench icon). In Fluidd, goto Configuration ( {…} icon ). Both web interfaces allow you to upload by directly drag and drop the files onto the their webpage.
3. Edit the printer.cfg file, under the `[mcu]` section, replace `{REPLACE WITH YOUR SERIAL}` with the **SKR Pico MCU path** you obtained in the previous steps.
4. Edit the printer.cfg file, under the `[mcu umb]` section, replace `{REPLACE WITH YOUR SERIAL}` with the **Picobilical MCU path** you obtained in the previous steps.
5. **DO NOT** mix up the MCU paths for the SKR Pico and Picobilical, doing so can result in unintented damage to your printer or mainboard.

### Initial Printer Setup and Tuning

With all the configuration files in place, you should now be able to use Fluidd/Mainsail to perform basic controls on your 3D printer. However, there are still a few more stepss you should follow before starting your first print.

1. Follow the [initial startup guide](https://docs.vorondesign.com/build/startup/) on the Voron documentation site.
2. Fine tune sensorless homing by reading this [article](https://docs.vorondesign.com/community/howto/clee/sensorless_xy_homing.html) by clee.
