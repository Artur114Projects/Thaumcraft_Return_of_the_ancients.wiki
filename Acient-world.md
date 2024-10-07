# Features and mechanics of the ancient world

## Armor penetration  
In the ancient world, all hits have a 50℅ chance to penetrate armor, this is done for balance and to increase the difficulty,  
in the configuration you can change this percentage in (Difficulty Settings -> additionalOffset)  
by default 0, the value 1 is ~45℅ 1.5 is ~40℅ -0.75 is ~55℅ -0.5 is ~60℅ -1 is 100℅ chance to penetrate

## Positive effects  
All mobs receive the speed effect of level 2, this can be configured in (Difficulty Settings -> speedAmplifier),  
the effect is not added to the boss, this can be configured in (Difficulty Settings -> iaAddSpeedEffectToBoss)

## Filtering items
at the moment you can take items only from mods thaumcraft, baubles,   
can be configured in (PortalSettings -> modId - there should be written modid mods),   
if you have items from mods that are not in the list, then you will not be allowed if you somehow bring unacceptable items into the ancient world,   then you will be given 30 seconds to remove them from your inventory, otherwise you will die.   
All this can be disabled in (PortalSettings -> checkItems).

# Generation
## Portal
Appears from -500 to 500 chunks on x and z, can be configured in   
(PortalSettings -> generationRange AT THE MOMENT IT DOESN'T WORK CORRECTLY)