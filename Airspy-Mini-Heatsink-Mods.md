It's not that well known, but the Airspy Mini can actually run at the higher sample rates usually reserved for the Airspy R2 (e.g. 10 MHz IQ / 20 MHz real-mode sampling). The official drivers for the Airspy don't allow running the Airspy Mini at these rates, but when using KA9Q-Radio, we can just specify `samprate = 20000000` and off we go..... with some caveats!

The Airspy Mini will run very hot when operating at 20 MHz, and doesn't have any thermal connection between the PCB and the metal case. To operate one safely at these rates we need to make some modifications to get the heat out of the PCB and into the case, and from there into a heatsink.

**CAUTION: These modifications will probably void any warranty you might have, and depending on their effectiveness, may result in damage to your device! Make these modifications at your own risk!**

## Opening up the Airspy Mini
The Airspy Mini PCB is held in the case with 4 screws, 2 at each end. One end-plate has a hole for the USB connector, the other has the SMA connector attached to it. For easier re-assembly, I recommend removing the covers at both ends. 

![airspy_mini_mod_1](https://github.com/user-attachments/assets/c8a6a307-118a-473f-9207-eec14bd94e2f)

## What we need to Heatsink
The main sources of heat in the Airspy Mini are the linear regulators, the main microcontroller, and the tuner IC. These are marked in the following image:
![airspy_mini_mod_2](https://github.com/user-attachments/assets/81ac5f36-7f3f-4a7d-91fb-1f97d6994065)

## Adding Thermal Pad
There's probably some other ways of achieving the result of thermally bonding the components to the case, but I'm doing it with thermal pad material. I used 2mm thickness Parker Chomerics Therm-A-Pad, but there's a range of other thermal pad material that you could use. It will be a lot easier if you use thermal pad that doesn't have a sticky layer.

The following photos show where I added segments of thermal pad to the PCB. I use a ~10x10mm square on the regulator on the bottom of the PCB, and 2 layers on top, with a cutout to avoid the switch.

![airspy_mini_mod_3](https://github.com/user-attachments/assets/2c69c0d9-52ab-49fe-bf4b-b87948ab99d8)
![airspy_mini_mod_4](https://github.com/user-attachments/assets/6dd139a9-fcd5-4194-a8d9-adbc36a391c2)

Once the pad is added, getting the PCB back into the case can be a little tricky. It slides in along a rail within the extruded aluminium case, and I found it easiest to insert the USB connector end first. I had to squish down the thermal pad a bit for the PCB to insert smoothly. The aim here is to avoid having the thermal pad catch on the case and get dragged off the parts we want to transfer heat from.

These photos show the pad in place inside the case. 
![airspy_mini_mod_5](https://github.com/user-attachments/assets/9bb66774-fdd2-4a1f-b092-f42401d970c0)
![airspy_mini_mod_6](https://github.com/user-attachments/assets/609c2d1f-e5bf-4e1a-9e23-c17e474d749b)

Note - the thermal pad is meant to be compressed for best effectiveness. We're not really doing that here, and it's not really possible to compress it properly and get the PCB? back in the case. It seems to work OK anyway.

## Heatsinks
Now we're coupling the heat from the PCB into the case, you can now attach a heatsink of your choice. I'm using a few surplus heatsinks from an old project, just cable-tied to the case.

![airspy_mini_mod_7](https://github.com/user-attachments/assets/2a929513-0e58-4e63-862d-78a2ff77b9b0)



