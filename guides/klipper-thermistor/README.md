<!-- Archive copy, not the original page. -->
> Archive copy of https://docs.ldomotors.com/guides/klipper-thermistor from 2026-12-25. Text and pictures belong to LDO Motors.

# Thermistors for Klipper - LDO Documentation

The following page details tips and tricks for configuring common thermistors in Klipper:

The product photos are for reference only, please first rely on the packaging of the thermistor for proper identification.

## NTC100K B3950

One of the most prolific thermistors used. If you are using one of these thermistors, we recommend using the following custom profile:

```
[thermistor Trianglelab-NTC100K-B3950]
temperature1: 25
resistance1: 103180
temperature2: 150
resistance2: 1366.2
temperature3: 250
resistance3: 168.6
```

For more information, see this [github discussion](https://github.com/Klipper3d/klipper/issues/4054#issuecomment-830721715).

## Semitec 104NT-4-R025H42G

This is the default thermistor profile from Klipper which is now included with the latest version. A custom profile is **NOT** required.  The information here is just for your reference. The datasheet can be found [here](https://atcsemitec.co.uk/wp-content/uploads/2019/01/Semitec-NT-4-Glass-NTC-Thermistor.pdf).

```
[thermistor ATC Semitec 104NT-4-R025H42G]
temperature1: 25
resistance1: 100000
temperature2: 160
resistance2: 1074
temperature3: 300
resistance3: 82.78
```

## CMFB103F3950FANT

In our Toolhead PCBs, we use an NTC10K SMT thermistor. The datasheet can be found [here](../../_files/klipper-thermistor/cmfb103f3950fant.pdf).

```
[thermistor CMFB103F3950FANT]
temperature1: 0.0
resistance1: 32116.0
temperature2: 40.0
resistance2: 5309.0
temperature3: 80.0
resistance3: 1228.0
```
