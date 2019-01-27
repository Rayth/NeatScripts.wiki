
> [https://github.com/Rayth/NeatScripts/blob/master/LumberJack.ns](https://github.com/Rayth/NeatScripts/blob/master/LumberJack.ns)


Use the link above to get the Script.

## SETTING
At the top of the script there are various settings as defined here:
* VALLEY_COORDS - This is the location of the valley you want to farm. Ideally this will be 1 mile away from the FARMING CITY.
* WAVES - This is the number of waves you want to send. The script times the waves so they are evenly spaced. You must have this number of available heroes in the farming city as well.
* HEROES - The heroes to send. At present, if your traininghero is name Trainer, it will not send him, or your best politics hero (hence the 8 waves)
* CAP_CITY_COORDS - This is the coordinates of your second city which will CAP the valley after you farm it. It will need scouts, and some spam heroes as well (around 4 or 5)
* CAP_HEROES - Heroes to send on cap waves. Currently same setting as above.
* CAP_TROOPS - Troops to send with a cap wave. When testing with 2.5k Scouts, I occasionally had a valley loss where it overlapped with evony tick for troop regen on valleys. 5k may solve this and still cap it. You can always increase this.
* MODIFIER - This is a tricky one and may take some modifying for different people. Without this number, my cap city was trying to attack around 50 seconds too late and would always fail to cap. I've messed around with different numbers and found 35 to be the best. When you first run the script, compare the times of your first hit from farming city and the first hit from cap city. Ideally you want maximum 15 seconds after your farm hit. 
* START_COUNT - This is the number of archers you want in your city before it starts farming IF the script pauses itself (see below)
* STOP_COUNT - When the script should stop farming to allow troops to regenerate (see below)
That is all the settings you should modify.

## Features
* Automatically selects troops based on Valley Level
* Calculates wave time (almost perfectly. Be aware of any updates)
* Will stop if troops fall below defined level.
* Will hold valley over maintenance. (Will modify at some point to allow valley to level up if it's lower than 10)
* Will automatically restart when troops rise again.

## Notes on Troop Levels
This script is designed to stop itself if troops fall below the STOP_COUNT number. When this happens, it will automatically turn on SafeValleyFarming for levels 8, 9 and 10 valleys. This allows for resources to continue coming in (albeit slower) and for troops to be trained. When the archers reach the START_COUNT number, the script will stop SafeValleyFarming and recall all troops. Once ALL troops have returned, it will resume farming the valley you designated.
**Note** - The script does not need to have equal to or more than the START_COUNT archers to start at first run. This number is purely used to resume after it pauses itself. For example, based on default settings, if you had 340,000 archers, the script will run until it drops to 300,000 then pause, and will resume at 350,000.