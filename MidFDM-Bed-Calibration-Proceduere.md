Going trough this procedure allows to calibrate or re-calibrate the bed leveling of MidFDM.

### When would you need to do it?

* every time you move the machine from one place to another (small movements on the same table will not count)
* if the initial layer is not sticking well
* if you did adjust the bed screws

### Step 1 - Remove everything from the bed

Before doing anything else, remove anything that is on the machine bed. 
This include old prints, but also any kind of tape etc.

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Bed_Removal_2.jpeg)

### Step 2 - Clean the bed from any residual

After removing anything from the bed, make sure to clean any residual you may have on it.
For example if you had tape, clean the bed with alcohol.
It's generally recommended to clean the bed anyway also to remove any dirt/dust from it. 

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Bed_Cleaning.jpeg)

### Step 3 - Clean the nozzle from any filament residual

If the nozzle has some PLA or ABS stick to it, remove it to have the tip of the extruder clean:

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Nozzle_Cleaning_3.jpeg)

### Step 4 - Prepare for automatic bed leveling

1. switch on the printer
2. open RepetierHost and connect to the printer:

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Rep_Connected_Connect.PNG)

3. go to manual tab:

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Rep_Connected_Goto_Manual_control.PNG)

4. make sure the hot end is disabled and at room temperature:

![](https://github.com/fab-machines/MidFDM/blob/main/media/bed_calibration/Rep_Connected_Manual_control_extruder.PNG)

### Step 4 - Execute bed leveling

Use the "Bed Leveling Script" (saved in RepetierHost from the computer for Ghana) or input the following G-Code commands manually:

- G28
- G29
- M500
- G28

To input the G-Code manually you can use the command line from RepetierHost:

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/gcode_command_line.PNG)


The overall procedure will take some minutes. 
In case it gets interrupted for any reason, you can just repeat it.

### Step 5 - Find the Z Offset

The Z offset needs to be readjusted every time you are (re)calibrating the bed.
In cura you can add the Z-Offset plugin by following the instructions in the link below:

[Add MidFDM to Cura](https://github.com/fab-machines/MidFDM/raw/main/Add%20MidFDM%20to%20Cura.pdf)

Open cura, and change the Z-Offset:

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Zoffset.PNG)

As initial value after a (re)calibration **0.4mm** is recommended, to avoid the nozzle to scratch on the bed plate.
You can decrease the Z offset in decrement of 0.05mm and test every time a print.
Once the first layer of the print sticks very well, then you have found your Z-Offset value, and you can keep it.

Below examples of:

1. well sticking filament:

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Well_sticking_2.jpeg)
![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Well_sticking_2.jpeg)

2. not well sticking filament:

![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Not_sticking_well.jpeg)
![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Not_sticking_well_2.jpeg)
![](https://github.com/fab-machines/MidFDM/raw/main/media/bed_calibration/Not_sticking_well._3jpeg)







