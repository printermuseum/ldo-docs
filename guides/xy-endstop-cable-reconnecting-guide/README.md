<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/guides/xy-endstop-cable-reconnecting-guide from 2026-12-25. Text and pictures belong to LDO Motors.

# XY Endstop Cable Repinning Guide - LDO Documentation

Some users in the initial batch of Voron 2.4 and Voron Trident Rev. D kits may have received endstop cables with the wrong pin connections. Connecting these incorrect cables to the Leviathan board will not damage the board, but X and Y endstops will not be working. Users who have received these incorrect cables can follow this guide to reconnect the pins.

## Identifying Incorrect Cables

The first thing you need to do before you start wiring is identify whether the XY endstop cables you receive are incorrect.

* The **incorrect cables** come with labels as **X STOP** and **Y STOP**.
* The **correct cables** come with the lables as **XES** and **YES.**
* Note the different pin positions between correct and incorrect cables\*\*.\*\*

|  |  |
| --- | --- |
| ![](../../_files/incorrect-xy-endstop-cable-1.jpg)  **Incorrect Cable** | ![](../../_files/correct-xy-endstop-cable.jpg)  **Correct Cable** |

## Repinning the X Endstop Connector

#### Step 1: Geting the wires out

A tweezer is recommended to depin the wires in this guide. If you don't have a tweezer, you can use the slot head screwdriver we have provided in the kit.

Let's start with the X endstop cable. We will need to remove the wire from position #3 (shown in the image below), the wire in position #1 does not need to be pulled out.

* Use the tweezer to poke into pin 3. Press firmly until you feel the retention tab being pressed down.
* Gently pull the wire out. Do not use excessive force when pulling out the pin, you should be able to pull out with light force as long as the retention tab is properly pressed down.
* If you feel resistance when pulling, the rentention tab is most likely not pressed down enough. keep trying and you will eventually be able to pull out the wire.

|  |  |  |
| --- | --- | --- |
| ![](../../_files/1-1.jpg) | ![](../../_files/retention-tab.jpg)  The retension tab needs to be pressed down so the wire can be pulled out. | ![](../../_files/1-3.jpg) |

#### Step 2: Restoring the Rentention Tab

Before reinserting the wire, we need to restore the retention tab to its original state. Use the tweezer to slightly bend the tab up, as shown in the right image.

|  |  |
| --- | --- |
| ![](../../_files/1-4.jpg) | ![](../../_files/1-5.jpg) |

### Step 3: Repining

Insert the wire into pin 2. Note the orientation of the retention tab. After insertion, check the security of the pin by lightly pulling on the wire. The retention tab should prevent the wire from being pulled out. If not, repeat the previous step.

|  |  |
| --- | --- |
| ![](../../_files/1-6.jpg) | ![](../../_files/1-7.jpg) |

### Comparison

|  |  |
| --- | --- |
| ![](../../_files/1-00.jpg)  **Incorrect Connection** | ![](../../_files/1-8.jpg)  **Correct Connection** |

## Repinning the Y Endstop Connector

We now need to repin Y endstop cable. Using the same method as the X endstop cable, remove the wire from pin 2 and insert it into pin 3.

|  |  |
| --- | --- |
| ![](../../_files/2-1.jpg)  **Incorrect Connection** | ![](../../_files/2-7.jpg)  **Correct Connection** |

## Continuity testing

Finally, we recommend using a multimeter to check the continuity according to following diagram:

* Connect pin 4 on the JST-XH 4P connector with pin 2 on the X Stop.
* Connect pin 3 on the JST-XH 4P connector with pin 1 on the X Stop.
* Connect pin 2 on the JST-XH 4P connector with pin 1 on the Y Stop.
* Connect pin 1 on the JST-XH 4P connector with pin 3 on the Y Stop.

![](../../_files/2-8a.jpg)
